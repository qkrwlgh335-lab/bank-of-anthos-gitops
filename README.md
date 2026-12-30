# Bank of Anthos | Terraform과 Argo CD로 관리하는 EKS 배포

## 프로젝트 개요

[Bank of Anthos 애플리케이션](https://github.com/qkrwlgh335-lab/bank-of-anthos-app)의 배포 환경을 Terraform으로 구성하고, Git에 기록한 이미지 태그를 Argo CD가 EKS에 반영하도록 연결했습니다. AWS에서는 로그인 요청까지, GCP에서는 **데이터베이스에 접근하지 않고 대기 클러스터를 확장한 뒤 원복하는 단계**까지 검증했습니다.

[실행별 증거](docs/cicd-validation.md) · [GCP 훈련 실행](https://github.com/qkrwlgh335-lab/bank-of-anthos-gitops/actions/runs/33595881758) · [Terraform 구성](terraform/)

## 기술 스택

- **인프라** · Terraform, AWS VPC, EKS, ECR, GKE, Artifact Registry
- **인증과 배포** · GitHub Actions, AWS IAM OIDC, GCP Workload Identity Federation, Kubernetes, Kustomize, Argo CD, External Secrets

## 아키텍처

```mermaid
flowchart TD
  CI[애플리케이션 CI] -->|동일 이미지| ECR[Amazon ECR]
  CI -->|동일 이미지| GAR[Artifact Registry]
  CI -->|태그 변경| Dev[dev overlay]
  Dev --> AWS[Argo CD · EKS]
  ECR -->|이미지| AWS
  ALB[ALB] --> App[EKS 서비스]
  AWS -->|동기화| App
  App --> RDS[RDS PostgreSQL]
  App --> Redis[Redis]
  Drill[승인된 플랫폼 훈련] --> DR[gcp-dr overlay]
  DR --> GCP[Argo CD · GKE]
  GCP --> Probe[검증용 Pod]
  GAR -->|이미지| Probe
```

두 경로의 검증 범위가 다릅니다. 훈련 중 GKE의 업무용 Deployment는 0개로 유지했고, 별도 [검증용 Pod](gitops/apps/bank-of-anthos/overlays/gcp-dr/platform-drill-probe.yaml)에서 각 이미지의 Python 또는 Java 버전 명령을 실행했습니다.

## 개인 담당 범위

- Terraform으로 AWS 인프라와 클러스터 부가 기능을 분리하고 [AWS OIDC](terraform/aws-infra/github-oidc.tf)와 [GCP WIF](terraform/gcp-cicd/main.tf)를 구성했습니다.
- [Argo CD Application](gitops/bootstrap/bank-of-anthos.yaml)에 환경별 Kustomize 경로를 연결했습니다. 앱 CI는 태그를 변경하고 Argo CD가 클러스터 상태를 맞춥니다.
- [Terraform 검사와 승인 절차](.github/workflows/terraform.yml), [GCP 훈련과 원복 절차](.github/workflows/dr-failover.yml)를 구성하고 실행 결과를 확인했습니다. 코드 작성과 수정에는 Codex를 활용했습니다.

## 주요 문제와 해결 과정

| 증상 | 원인과 조치 |
| --- | --- |
| GitHub Actions에서 AWS 역할 인수 실패 | IAM 신뢰 정책이 실제 OIDC subject와 달랐습니다. CloudTrail 기록에 맞춰 신뢰 조건을 제한하고 ECR 게시와 Terraform plan을 다시 확인했습니다. |
| EKS에서 서비스 시작 실패 | 인증 정보 없이 Google 추적 기능이 활성화돼 있었습니다. [PoC에서 추적을 비활성화](https://github.com/qkrwlgh335-lab/bank-of-anthos-gitops/commit/aad0f16ed44d4e4b3875826c711d29a8afcb1b27)한 뒤 Argo CD 동기화와 Pod 상태를 확인했습니다. |
| DB 없이 DR 환경을 점검해야 하는 상황 | 업무 서비스를 중지한 채 [검증용 Pod 활성화](https://github.com/qkrwlgh335-lab/bank-of-anthos-gitops/commit/6e56b87ed514aba513e5e71d0b160625c9a6ade8)와 [원복](https://github.com/qkrwlgh335-lab/bank-of-anthos-gitops/commit/be7a7f57b7d4c021146262a6e86913981a52ea6e)을 분리했습니다. |

## 검증 결과와 증거

| 범위 | 판정 및 근거 |
| --- | --- |
| AWS 서비스 경로 | [실행 기록](docs/cicd-validation.md)에서 Argo CD Synced / Healthy, 앱 6개와 Redis Ready, ALB 준비 상태와 로그인 후 HTTP 200 확인 |
| GCP 플랫폼 훈련 | [승인 후 실행](https://github.com/qkrwlgh335-lab/bank-of-anthos-gitops/actions/runs/33595881758)에서 GKE 노드 1→3→1, 이미지 6개 실행 및 원복 확인. [원복 후 점검](https://github.com/qkrwlgh335-lab/bank-of-anthos-gitops/actions/runs/33596478999) 성공 |
| Terraform | [6개 루트 검사와 AWS plan](https://github.com/qkrwlgh335-lab/bank-of-anthos-gitops/actions/runs/33658283575) 성공. 외부에서 삭제된 EKS의 재생성 계획이 포함되어 apply는 보류 |
| DB와 트래픽 전환 | [승인형 DR 설계](docs/dr-approval-design.md)와 일부 워크플로가 있습니다. 훈련에서 DB 검사·승격·트래픽 전환 작업은 건너뛰었습니다. DNS 전환은 설계 단계입니다. |

## 저장소 구조

| 경로 | 역할 |
| --- | --- |
| [terraform/](terraform/) · [IaC 목록](docs/iac-inventory.md) | AWS와 GCP 리소스, 환경별 설정 |
| [gitops/bootstrap/](gitops/bootstrap/) · [overlays/](gitops/apps/bank-of-anthos/overlays/) | Argo CD가 추적할 환경과 배포 상태 |
| [.github/workflows/](.github/workflows/) · [scripts/](scripts/) | Terraform 실행, DB 준비, 승인형 훈련 |
| [GitHub 설정](docs/github-setup.md) · [운영 절차](docs/runbook.md) · [변경 이력과 검증 범위](docs/phase1-hardening-status.md) | 당시 실행 조건과 후속 보완 사항 |

## 한계와 개선 방향

2026년 9월 실습 환경의 검증 기록입니다. Cloud SQL 승격 후 쓰기 권한과 데이터 정합성, DNS 전환을 포함한 전체 복구는 검증하지 않았고 **RTO·RPO도 측정하지 않았습니다.** 다음 훈련에서는 전환 전후의 마지막 커밋 데이터와 사용자 요청이 다시 성공한 시점을 함께 기록해야 합니다.
