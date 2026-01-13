# 4단계: Docker 컨테이너화 배포

## 시스템 구조도

### [DEV 환경]
![DEV Architecture](https://s3.ap-northeast-2.amazonaws.com/howard.ha-ktb-community/docs/step4_dev_architecture.png)

### [PRD 환경]
![PRD Architecture](https://s3.ap-northeast-2.amazonaws.com/howard.ha-ktb-community/docs/step4_prd_architecture2.png)

---

## 1. 아키텍처 주요 특징 및 설계 근거

|번호|특징|근거|
| :----- | :----- | :---------- |
| 1 | **Public / Private Subnet 분리** | **외부 접근 차단 및 보안 강화**: 도장콕 서비스의 경우 쉬운 계약서 기능을 위해 사용자의 주택 임대차 계약에 대한 요약 정보라는 예민한 정보를 저장하게 되므로 보안이 중요합니다. 그렇기에 데이터베이스까지 Public Subnet에 두어 공격 포인트로 노출시키는 것은 보안 관점에서 좋지 않습니다. 따라서 직접적인 인터넷 연결이 필요한 리소스(ALB, Bastion & NAT Instance)만 Public Subnet에 배치하고, 실제 비즈니스 로직을 처리하는 애플리케이션 및 데이터베이스 인스턴스는 모두 Private Subnet에 격리 배치하여, **외부에서 직접 접근 가능한 경로를 원천 차단**함으로써 외부로부터의 악의적인 공격 위험을 근본적으로 줄였습니다. |
| 2 | **Bastion & NAT Instance 구성** | **비용 최적화 및 관리 가능한 가용성 선택**: AWS NAT Gateway나 SSM 같은 완전 관리형 서비스가 가용성 측면에서는 유리하지만, 현재 도장콕의 적은 서비스 트래픽 규모를 감안하여 **비용 효율성**을 우선순위에 두었습니다. 특히 **아웃바운드 트래픽이 대부분 OAuth 2.0 인증 요청 정도로 매우 적은 편**이기에 고성능의 게이트웨이는 불필요하다고 판단했습니다. NAT Instance의 단점인 단일 장애점 문제는 철저한 **리소스 모니터링(CPU, Network In/Out)**으로 대응 가능하므로, 이를 통해 인프라 비용을 합리적으로 절감하고자 했습니다. |
| 3 | **애플리케이션(FE, BE) / 데이터 계층(DB, Cache) 서브넷 분리** | **보안 위협 확산 방지**: 도장콕은 사용자의 **주택 임대차 계약 요약 정보**를 저장하고 있어 데이터 보호가 무엇보다 중요합니다. 이에 DB와 Cache 서버를 웹 애플리케이션과 분리된 별도의 서브넷에 격리했습니다. 이는 웹 서버가 침해당하더라도 공격자가 **데이터베이스 영역으로 쉽게 접근하지 못하도록 네트워크 장벽을 한 겹 더 구축**하여, 최후의 보루인 핵심 데이터를 안전하게 방어하기 위함입니다. |
| 4 | **FE / BE를 서로 다른 인스턴스로 분리** | **독립적인 리소스 관리 및 확장**: 현재 단계에서 도장콕은 본격적이 성장기에 돌입했음을, 그리고 이에 따라 마케팅 이벤트나 신규 기능 출시에 따라 예측하기 힘든 다양한 트래픽 패턴이 발생할 수 있음을 가정하고 있습니다. Frontend(Next.js)와 Backend(Spring Boot)의 상이한 리소스(CPU/Memory) 점유 특성을 고려하여 물리적 인스턴스를 분리함으로써, 특정 레이어의 부하가 전체 시스템 장애로 전파되는 것을 막고 각자의 필요에 따라 독립적으로 유연하게 확장(Scale-out)할 수 있도록 설계했습니다. |
| 5 | **FE / BE 인스턴스 Auto Scaling Group (ASG) 구성** | **트래픽 유연 대응 및 고가용성**: '도장콕'은 사용자가 언제든 자신의 소중한 계약 정보를 확인해야 하므로 24/365 중단 없는 서비스가 보장되어야 합니다. 초기 마케팅 단계에서 발생할 수 있는 급격한 사용자 유입(Spike Traffic)이나, 반대로 트래픽이 저조한 새벽 시간대의 비용 낭비를 막기 위해 ASG를 도입했습니다. 이를 통해 트래픽에 맞춰 자동으로 리소스를 조절하고, 인스턴스 장애 시 즉시 새 인스턴스로 대체하는 자가 치유(Self-Healing) 메커니즘을 통해 서비스 안정성을 높였습니다. |
| 6 |  **DB, Cache를 네이티브 설치가 아닌 Docker Container로 구성** | - **운영 효율성 극대화 및 환경 일관성**: DB와 캐시를 Docker로 컨테이너화함으로써, 신규 개발자 온보딩 시 복잡한 설치 과정 없이 명령어 하나로 즉시 개발 환경을 구축할 수 있게 하여 생산성을 높였습니다. 또한 로컬과 운영 환경을 동일하게 유지하여 런타임 환경 차이로 인한 이슈를 사전에 차단했습니다. <br> - **자원격리 및 효율성** 현재 설계의 경우 하나의 DB, Cache 인스턴스에 여러 개의 서비스가 같이 실행되는 구조입니다 (MySQL & MongoDB / Redis Queue & Redis Cache 등). 컨테이너화를 통해서 동일 인스턴스 내에서 실행되는 여러 서비스들의 실행환경을 격리하고 자원 사용량을 제한하여 시스템의 안정성을 확보할 수 있습니다. <br> - **업그레이드 및 롤백 용이성**: DB, Cache의 버전을 업데이트하려는 경우 기존 바이너리를 삭제하고 새 버전을 설치해야 합니다. 해당 작업 실패 시 롤백이 어렵고 위험한 작업입니다. 하지만 컨테이너화한 경우 Image Tag만 변경하여 재배포하면 되고, 문제시에도 Tag만 수정하여 즉각적인 롤백이 가능합니다. <br> -> 컨테이너가 가지는 휘발성 문제의 경우 Docker Volume을 사용하여 영속성을 확보할 수 있습니다. |
| 7 | **RDS, ElastiCache 같은 관리형 서비스 대신 인스턴스에 직접 설치** | **비용 효율성 중심의 실리적 선택**: 관리형 서비스(RDS 등)는 편리하지만 비용이 2~3배 높습니다. 초기 자본이 한정된 도장콕은 관리형 서비스 비용을 아껴 인스턴스 성능(Scale-up)에 투자하는 것이 실리적이라 판단했습니다. 단일 장애점(SPOF) 리스크는 주기적인 스냅샷 및 Binary Log 백업 자동화로 보완했으며, Redis도 단순 캐시 용도로만 사용하여 고가용성 구성의 복잡도와 비용을 덜어냈습니다. |
| 8 | **ECR, Cloud Artifact Registry를 통한 컨테이너 버전 관리** | **클라우드 네이티브 환경 최적화 및 보안**: 멀티 클라우드를 운영하는 도장콕 환경에서, 외부 레지스트리(Docker Hub) 사용 시 발생할 수 있는 네트워크 지연과 보안 리스크를 제거하기 위해 각 벤더의 네이티브 레지스트리(ECR, AR)를 채택했습니다. 이를 통해 클라우드 내부 네트워크를 통해 대용량 이미지를 전송하 IAM 기반의 정교한 접근 제어를 구현하여 속도와 보안성을 확보했습니다. |
| 9 | **Code Deploy를 통한 배포 제어** | **배포 속도 혁신 및 서비스 연속성 보장**: 단순 ASG 인스턴스 교체 방식은 VM 부팅 시간(수 분)이 소요되어 빠른 배포라는 컨테이너의 장점을 퇴색시킵니다. 이에 CodeDeploy를 도입하여 실행 중인 인스턴스 내에서 **Agent가 이미지만 즉시 교체(Pull & Restart)**하도록 했으며, 이를 통해 배포 시간을 초 단위로 단축하고 무중단 배포(Blue/Green)를 빠르고 안정적으로 수행할 수 있게 되었습니다. |
| 10 | **GCP AI 인프라를 여러 개의 인스턴스로 구성 (Instance Group)** | **고비용 AI 자원의 효율적 격리**: AI 모델이 핵심 경쟁력인 도장콕이지만, 값비싼 GPU 인스턴스에 웹 서버(FastAPI)나 벡터 DB까지 모두 올리는 것은 비효율적입니다. 따라서 **고가의 GPU 인스턴스에는 순수 모델 추론**만 맡기고, 가벼운 API 로직은 **저렴한 CPU 인스턴스**로 분리했습니다. 이 구조는 비용을 획기적으로 낮출 뿐만 아니라, 모델 업데이트 시에도 API 서버 중단 없이 유연한 확장을 가능하게 합니다. |
| 11 | **AI 모델 Auto Scaling 적용** | **비용 최적화를 위한 투 트랙(Two-track) 전략**: AI 추론 요청 트래픽의 변화가 큰 서비스 특성을 고려하여, GPU 인스턴스 그룹을 **'On-Demand(상시)'**와 **'Spot VM(확장)'**으로 이원화했습니다. 기본 부하는 안정적인 On-Demand로 처리하고, 급증하는 트래픽은 최대 91% 저렴한 Spot VM으로 처리하여, **AI 인프라 비용을 최소화하면서도 폭발적인 트래픽에 유연하게 대응**할 수 있는 경제적인 구조를 완성했습니다. |
| 12 | **Grafana & Prometheus 기반 모니터링** | **멀티 클라우드 통합 가시성 확보**: AWS와 GCP로 분산된 도장콕의 인프라를 개별 모니터링 도구(CloudWatch, Stackdriver)로 관리하는 것은 운영 비효율을 초래합니다. 따라서 CSP에 관계없이 중립적인 Prometheus와 Grafana를 도입하여 모든 클라우드 리소스를 하나의 대시보드(Single Pane of Glass)로 통합하여 관리 및 모니터링하고자 별도로 모니터링 서버를 구축하게 되었습니다. |


## 2. 컨테이너화 결정 이유 및 도입 범위
> 도입 배경 및 이유에 대한 모든 내용은 Step1 ~ 3 (빅뱅배포 및 CI/CD가 적용된 인프라)와 비교한 기준으로 작성하였습니다.

### 도입 배경 및 결정 이유
'도장콕'은 AWS와 GCP를 모두 활용하는 멀티 클라우드 환경으로, 각 클라우드 별로 그 역할이 명확히 구분되어 있습니다. 이러한 분산 환경에서 인프라 관리의 복잡성을 해결하고 배포 안정성을 확보하기 위해 다음 6가지 핵심 이유로 컨테이너화를 결정했습니다.

|번호|이유|근거|
|-----|-----|----------|
| 1 | **런타임 환경 통일** | AWS(Spring Boot, Next.js)와 GCP(Python/FastAPI)라는 서로 다른 환경과 OS 버전(Ubuntu, Amazon Linux 등) 차이로 인해 발생하는 **라이브러리 호환성 문제**를 Docker 이미지로 통일하여 해결했습니다. 개발자의 로컬 환경(Mac)과 실제 운영 서버 간의 **OS 및 의존성 불일치로 인한 예기치 못한 버그를 원천 차단**하고, 표준화된 실행 환경을 보장합니다. |
| 2 | **AMI 및 스냅샷 관리 비용 절감** | **스토리지 비용 효율화 및 형상 관리**: 서비스 버전마다 수십 GB의 무거운 AMI를 개별 생성하는 대신, 텍스트 기반의 Dockerfile로 인프라 형상을 관리하여 효율성을 높였습니다. 런타임 환경은 Docker와 AWS CLI만 설치된 단일 Golden AMI 하나만 유지하면 되므로, 다수의 AMI 보관으로 인해 누적되는 EBS 스냅샷 비용을 절감하고, Git을 통해 인프라 변경 이력을 투명하게 추적할 수 있습니다. |
| 3 |  **어디서든 즉시 실행 가능한 AI 환경** | NVIDIA 드라이버, CUDA 버전, Python 라이브러리 등 의존성이 복잡한 AI 모델 구동 환경을 컨테이너로 패키징했습니다. 이를 통해 GCP GPU 인스턴스 유형이 변경되더라도 별도의 드라이버 재설정 없이 즉시 모델을 서빙할 수 있는 이식성을 확보했습니다. |
| 4 | **클라우드 벤더 종속성 최소화** | **인프라 통합 및 이전의 유연성 확보:** 스타트업인 '도장콕'은 향후 예산 변화나 파트너십에 따라 AWS 또는 GCP 단일 CSP로 인프라를 통합해야 할 가능성이 존재합니다. 특정 벤더의 종속적인 기술(Lambda, Cloud Run 등) 대신 표준화된 Docker 기술을 도입함으로써, 언제든 인프라를 이전하거나 통합할 수 있는 비즈니스 유연성을 확보했습니다. |
| 5 | **보안 패치 및 취약점 관리 표준화** | OS나 특정 서비스를 업데이트하는 번거로운 작업 없이, 베이스 이미지만 최신 버전으로 변경하여 다시 빌드함으로써 보안 패치를 즉시 적용할 수 있게 됨으로써 보안 패치나 취약점 관리와 같은 유지보수 작업의 공수를 최소화하였습니다. |


### 도입 범위 및 근거

| 구분 | 도입 대상 리소스 | 선정 근거 |
| :--- | :--- | :--- |
| **Service Layer** | Next.js(FE), Spring Boot(BE) | 로컬 개발 환경과 실제 배포 환경(Spring/Node 런타임)을 일치시켜 **환경 차이로 인한 버그를 원천 차단**하고, 언어별로 상이한 배포 프로세스를 이미지 배포로 표준화하기 위해 도입하였습니다. |
| **Data Layer** | MySQL, MongoDB, Redis | 로컬과 운영 환경의 DB 버전 및 설정을 일치시켜 환경 차이로 인한 이슈 방지하기 위함입니다. |
| **AI Layer** | FastAPI, AI Models | OS/Driver 의존성이 높은 AI 환경을 격리하여 이식성 확보 및 GPU 리소스와 런타임의 분리 운영을 위해 도입하였습니다. |
| **DevOps** | CI/CD Pipeline | 모든 배포 단위를 컨테이너 이미지로 통일하여, 서비스(FE/BE/AI)별로 상이하던 배포 파이프라인 구조를 **표준화(Build → Push → Deploy)**하고 관리의 일관성을 확보하기 위해 도입하였습니다. |

---

## 3. Docker 도입으로 인한 개선 효과 및 영향
> 해당 파트에서 다루는 개선 효과 및 영향에 대한 내용은 Step1 ~ 3 (빅뱅배포 및 CI/CD가 적용된 인프라)와 비교한 기준으로 작성하였습니다.

### 정량적 개선 지표 (예상)

| 항목 | Before (VM 직접 배포 / 개별 AMI) | After (Docker 컨테이너 / 통합 AMI) | 개선 효과 |
| :--- | :--- | :--- | :--- |
| **Code Deploy 기준 배포 스크립트 복잡도** | **200라인 이상** (언어별 설치/실행 스크립트 개별 관리) | **30라인 이하** (표준화된 Docker 명령어로 통합 관리) | **유지보수 코드 85% 감소** |
| **개발 환경 온보딩** | **약 2시간** (언어/DB/로컬 설정 가이드 의존) | **약 10분** (`docker-compose up` 단일 명령) | **준비 시간 90% 단축** |
| **AMI 스토리지 비용** | **90GB+** (FE/BE/AI 각 30GB AMI 별도 관리) | **30GB** (Docker만 설치된 공통 Base AMI 1개) | **스토리지 66% 절감** |

### 시스템 영향
| 영향 분야 | 주요 내용 |
| :--- | :--- |
| **AWS 운영 효율성 증대** | ASG 및 CodeDeploy 연동 시, 복잡한 설치 스크립트 대신 단순한 이미지 교체(docker run) 방식을 사용하여 배포 프로세스를 단순화하고 휴먼 에러 가능성을 최소화 |
| **GCP AI 운영 안정성** | AI 모델 실행에 필수적인 복잡한 Python 라이브러리 및 GPU 드라이버 의존성을 컨테이너 이미지로 패키징하여 배포 실패율 감소 |
| **전체적인 시스템 안정성 향상** | 미들웨어(DB, Cache)와 애플리케이션(FE, BE, AI)을 모두 격리된 컨테이너 단위로 관리함으로써, 자원 간섭을 방지하고 시스템 전체의 안정성 향상 |

---

## 4. 컨테이너 이미지 관리 방안

### 4.1 이미지 태깅 및 배포 전략 (Dual Tagging)
빌드된 단일 이미지에 대해 **두 가지 태그를 동시에 부여(Dual Tagging)**하여 레지스트리에 Push 하는 전략을 사용합니다.
1.  **Unique Tag (버전 식별용)**: 아래의 환경별 태깅 규칙을 따르며, 이미지의 고유 버전을 식별하고 보존하기 위한 용도입니다. 장애 발생 시 **롤백**하거나 특정 시점의 이미지를 추적할 때 사용합니다.
2.  **Latest Tag (배포용)**: 항상 최신 빌드본을 가리키는 태그입니다. 모든 인스턴스와 배포 스크립트(CodeDeploy 등)에서는 `latest` 태그만을 Pull 하도록 설정하여, 버전별로 스크립트를 수정할 필요 없이 **배포 명령어를 단순화하고 통일**합니다.

### 4.2 태깅 패턴 상세 (Unique Tag 규칙)
*   **dev 환경**: `dev-{branch}-{timestamp}` (예: `dev-feat-login-202601121400`)
    - 개발 및 스테이징 환경 배포용으로 실시간 변경 사항을 추적합니다.
*   **prod 환경**: `prod-{version}-{commit}` (예: `prod-v1.0.2-a1b2c3d`)
    - 운영 환경용으로 명확한 버전 관리 및 장애 시 즉각적인 롤백 포인트를 제공합니다.

### 4.3 이미지 레지스트리 활용 계획
각 클라우드의 지역(Region) 내 통신 속도와 보안을 고려하여 레지스트리를 분리 운영합니다.
*   **AWS ECR**: 서비스 전반(FE, BE)의 이미지를 관리하며 AWS CodeDeploy와 연동하여 사용합니다.
*   **GCP Artifact Registry**: AI 모델을 호출하는 FastAPI 이미지를 전용으로 관리하여 GCP 인프라 내 배포를 가속화합니다.

---

## 5. 배포 절차의 변화

### 기존 배포 (설계 1 ~ 3단계, 빅뱅배포 및 CI/CD가 적용된 인프라)
![배포 절차 다이어그램 - 기존](https://s3.ap-northeast-2.amazonaws.com/howard.ha-ktb-community/docs/step4_dev_deploy.png)
| 순서 | 이벤트 | 설명 |
| :--- | :--- | :-- |
| 1 | Push or PR Merge | 코드 작성자가 특정 Branch에 Push 또는 PR Merge를 수행  |
| 2 | Github Workflow Triggering | 사전에 정의된 CI/CD Workflow가 Triggering |
| 3 | Run Github CI/CD Workflow | CI/CD Workflow 실행. 현재 코드를 빌드하고, 그 결과를 Github Artifacts에 업로드한 뒤, 이를 다운 받아 EC2 인스턴스에 SCP로 전송 |
| 4 | Run Application | 전달받은 빌드 파일을 실행. 이때 기존 애플리케이션을 종료하고 새로운 버전을 준비 및 실행하는 중에 일시적인 다운타임 발생 |

### 컨테니어화된 인프라 환경의 배포
![배포 절차 다이어그램 - 컨테이너화](https://s3.ap-northeast-2.amazonaws.com/howard.ha-ktb-community/docs/step4_prd_deploy.png)
####  AWS 영역 (FE, BE)
| 순서 | 이벤트 | 설명 |
| :--- | :--- | :-- |
| 1 | Push or PR Merge | 개발자가 특정 브랜치에 코드를 Push하거나 PR Merge를 수행하여 변경 사항 반영 |
| 2 | GitHub Workflow Triggering | 사전에 정의된 GitHub Actions CI/CD 워크플로우가 자동으로 트리거됨 |
| 3 | Run GitHub CI/CD Workflow | CI/CD 파이프라인이 실행되어 최신 코드를 기반으로 Docker 이미지 빌드 수행 |
| 4 | Docker Image Push to Registry | 빌드 완료된 Docker 이미지를 AWS ECR(Elastic Container Registry)로 Push |
| 5 | Code Deploy 배포 시작 | GitHub Actions가 AWS CodeDeploy에 새로운 배포 요청을 전송하여 배포 프로세스 시작 |
| 6 | ASG 복제본 생성 | CodeDeploy가 Blue/Green 배포 전략에 따라 새로운 Auto Scaling Group(Green 그룹) 생성 |
| 7 | 트래픽 전환 및 배포 마무리 | 새 그룹(Green)의 정상 가동이 확인되면 로드밸런서 트래픽을 전환하고, 기존 그룹(Blue)을 종료하여 배포 완료 |

#### GCP 영역 (AI Fast API)
| 순서 | 이벤트 | 설명 |
| :--- | :--- | :-- |
| 1 | Push or PR Merge | 개발자가 특정 브랜치에 코드를 Push하거나 PR Merge를 수행하여 변경 사항 반영 |
| 2 | GitHub Workflow Triggering | 사전에 정의된 GitHub Actions CI/CD 워크플로우가 자동으로 트리거됨 |
| 3 | Run GitHub CI/CD Workflow | CI/CD 파이프라인이 실행되어 AI 모델 코드를 포함한 Docker 이미지 빌드 수행 |
| 4 | Docker Image Push to Registry | 빌드 완료된 이미지를 GCP Artifact Registry로 Push(업로드) |
| 5 | Update Instance Template | 새로운 Docker 이미지 태그를 참조하도록 MIG(Managed Instance Group)의 인스턴스 템플릿 버전을 갱신 |
| 6 | Trigger Rolling Update | MIG에 롤링 업데이트(Rolling Update)를 요청하여 구버전 인스턴스를 신버전으로 순차 교체 시작 |
| 7 | Health Check 및 배포 마무리 | 서비스 무중단을 위해 여유 인스턴스를 추가 생성하여 순차 교체하고, 헬스 체크 통과 시 배포 완료 |

### 기존 배포방식과의 차이점

표면적으로는 배포 단계(Build → Push → Deploy)가 세분화되어 복잡도가 증가한 것처럼 보일 수 있습니다. 하지만 이는 복잡한 배포 로직을 이미지 단위로 추상화하고 격리시킨 결과입니다. 실제 운영 관점에서는 다음과 같은 명확한 이점을 통해 관리의 단순화와 시스템의 안정성을 동시에 확보했습니다.

| 차이 | 내용 |
| :--- | :--- |
| **배포 스크립트의 획기적 단순화** | 언어 및 환경별로 파편화되어 관리하기 어렵던 수백 라인의 설치 스크립트가 표준화된 Docker 명령어 몇 줄로 대체되어 유지보수성이 크게 향상되었습니다. |
| **휴먼 에러 원천 차단** | 수동 개입 가능성이 높았던 복잡한 절차를 자동화된 파이프라인으로 전환함으로써, 운영자의 실수로 인한 장애 가능성을 사전에 방지합니다. |
| **검증된 무중단 배포** | ASG/MIG와 연동된 정교한 트래픽 제어를 통한 무중단 배포로, 배포 중에도 사용자에게 끊김 없는 안정적인 서비스를 제공합니다. |

### 무중단 배포전략

현재 설계에서는 무중단 배포전략을 Blue/Green과 Rolling을 하이브리드로 사용하고 있습니다. 해당 무중단 배포전략을 적용한 곳과 그 이유는 다음과 같습니다.
| CSP | 무중단 배포전략 | 이유 |
| :--- | :--- | :--- |
| AWS | Blue/Green | **데이터 정합성 보장을 위한 선택**: '도장콕'의 핵심 기능인 쉬운 계약서, 집노트 기능은 버전 간 로직 차이가 발생할 경우 데이터 정합성 문제를 일으킬 수 있습니다. 따라서 구버전과 신버전이 공존하는 Rolling 배포 대신, 트래픽을 일시에 신버전으로 전환하는 Blue/Green 방식을 채택하여 사용자에게 **항상 동일한 버전의 로직으로 일관된 계약 분석 결과를 제공**하고 서비스 신뢰도를 확보하고자 했습니다. |
| GCP | Rolling | **GCP 설계 철학 및 효율성**: GCP는 VM 단위의 Blue/Green 배포를 네이티브하게 지원하지 않아(컨테이너 중심 철학), 적용 시 Blue/Green Pool을 별도로 사전 구성하고 관리해야 하는 등 시스템 복잡도가 과도하게 증가합니다. 이에 반해 강력하게 지원되는 MIG Rolling Update를 사용함으로써 추가적인 인프라 관리 부담 없이 비용 효율적으로 무중단 배포를 구현했습니다. |

---

<br>

## 6.도장콕 Docker 기술 구성 명세

도장콕 서비스의 Docker 컨테이너화를 위한 기술 구성 명세서.

### 6.1 서비스 구성

| 서비스 | 기술 스택 | 역할 |
|--------|----------|------|
| Frontend | Next.js  | 사용자 인터페이스 |
| Backend | Spring Boot | REST API, 비즈니스 로직 |
| AI Server | FastAPI + LangChain | AI 오케스트레이션 |
| Vector DB | ChromaDB | RAG용 벡터 검색 |
| LLM Server | vLLM + LoRA | LLM 추론 (GPU) |



### 6.2 인프라 구성

| 항목 | 선택 | 이유 |
|------|------|------|
| **아키텍처** | ARM64 (기본) | 20~40% 비용 절감 |
| **클라우드** | 멀티클라우드 (AWS + GCP) | 관심사 분리, GCP 크레딧 활용 |
| **예외** | vLLM은 x86_64 | ARM GPU 미지원 |

**멀티클라우드 선택 근거:**

| 근거 | 설명 |
|------|------|
| **GCP 크레딧** | 프리티어 크레딧으로 AI/GPU 비용 최적화 |
| **관심사 분리** | FE/BE(비즈니스) ↔ AI(추론) 도메인 분리 |
| **장애 격리** | AI 장애 시에도 커뮤니티/집노트 정상 동작 |
| **운영 인력** | 팀 6명 중 인프라 담당 2명으로 관리 가능  |


---

## 7. 컨테이너 구성표

| 서비스명 | 베이스 이미지 | 아키텍처 | 포트 |
|---------|-------------|----------|------|
| `frontend` | `node:20-alpine` | ARM64 | 3000 |
| `backend` | `amazoncorretto:21-alpine` | ARM64 | 8080 |
| `ai-server` | `python:3.11-slim` | ARM64 | 8100 |
| `chromadb` | `chromadb/chroma:1.0` | ARM64 | 8000 |
| `vllm` | `vllm/vllm-openai:v0.4.0` | x86_64 | 8001 |
| `mysql` | `mysql:8.0` | ARM64 | 3306 |
| `redis` | `redis:7-alpine` | ARM64 | 6379 |

> 클라우드 배치는 6.2 인프라 전략 참고 (AWS: FE/BE/Redis/MySQL, GCP: AI/Vector/LLM)

---

## 8. 베이스 이미지 선정 근거

### 8.1 Frontend: `node:20-alpine`

| 항목 | 내용 |
|------|------|
| **ARM 지원** | ✅ linux/arm64 공식 빌드 |
| **이미지 크기** | ~180MB (런타임 포함) |
| **빌드 방식** | 멀티스테이지 (빌드 → 런타임 분리) |
| **선정 이유** | SSR을 위해 Node.js 런타임 필수 |

**렌더링 전략 (페이지별):**

| 렌더링 | 적용 페이지 | 이유 |
|--------|------------|------|
| **SSR** | 매물 상세 | 동적 데이터, SEO 필요 |
| **ISR** | 매물 목록 | 주기적 재생성, 캐시 활용 |
| **SSG** | 약관, 온보딩 | 정적 콘텐츠, 빌드 시 생성 |

### 8.2 Backend: `amazoncorretto:21-alpine`

| 항목 | 내용 |
|------|------|
| **ARM 지원** | ✅ linux/arm64 공식 빌드 (Graviton 최적화) |
| **이미지 크기** | ~200MB (JRE 기준) |

Backend는 AWS Graviton(ARM64) 인스턴스에서 운영된다. OpenJDK 배포판 중 Graviton 전용 최적화가 포함된 Amazon Corretto를 선택했다.

**Corretto의 Graviton 최적화:**

| 최적화 | 효과 |
|--------|------|
| **Atomic operation 패치** | lock-contention 환경에서 성능 향상 (11.0.9+) |
| **AES/GCM 하드웨어 가속** | 암호화 연산 3.5~5x 성능 향상 |
| **Thread.onSpinWait()** | Graviton 전용 스핀락 최적화 |

**암호화가 중요한 이유:**

도장콕은 민감한 부동산 계약 문서를 다룬다.

| 문서 | 포함 정보 | 보호 필요성 |
|------|----------|------------|
| 임대차계약서 | 보증금, 월세, 계약 조건 | 금융 정보 |
| 등기부등본 | 소유자, 권리관계, 주소 | 개인정보 |

개인정보보호법상 개인정보의 네트워크 전송 시 암호화가 의무다. 사용자가 계약서를 업로드/다운로드할 때마다 TLS(HTTPS)를 통해 AES/GCM 암호화가 수행된다. 동시 요청이 증가하면 암호화 연산 부하도 늘어나는데, Graviton 하드웨어 가속이 이를 경감할 수 있다.

**출처:** [AWS Graviton Getting Started - Java](https://github.com/aws/aws-graviton-getting-started/blob/main/java.md)


### 8.3 AI Server: `python:3.11-slim`

| 항목 | 내용 |
|------|------|
| **ARM 지원** | ✅ Debian 기반 ARM64 네이티브 |
| **이미지 크기** | ~150MB |

AI Server는 GCP Tau T2A(ARM64)에서 운영되며, LangChain·numpy·chromadb-client 등 AI 라이브러리를 사용한다. 이 라이브러리들은 glibc를 전제하므로, Debian 기반인 `python:3.11-slim`을 선택했다.

numpy, pandas 같은 AI 라이브러리는 내부에 C/Fortran으로 작성된 확장 모듈을 포함한다. Python 패키지 저장소(PyPI)에는 이런 패키지들이 미리 컴파일된 바이너리 형태인 wheel(.whl)로 올라가 있는데, 대부분 glibc 기반 리눅스(manylinux)용으로 빌드되어 있다.

Alpine은 musl libc 기반이라 이 wheel이 호환되지 않는다. 그래서 Alpine에서는 소스 코드를 받아 직접 컴파일해야 하는데, numpy 하나 컴파일하는 데만 수 분이 걸린다. AI Server처럼 의존성이 많은 서비스는 이 빌드 시간이 누적되어 CI/CD 병목이 된다.

slim 이미지는 glibc 기반이므로 PyPI의 wheel을 그대로 설치할 수 있다. 컴파일 없이 바이너리를 풀기만 하면 되니 설치 시간이 수십 분에서 수십 초로 단축된다. 이미지 크기는 Alpine보다 50MB 정도 크지만, CI/CD 속도 개선이 더 실익이 크다.

도장콕 AI Server는 ARM64 인스턴스(GCP Tau T2A)에서 운영된다. PyPI의 wheel은 대부분 x86_64용이지만, numpy, pandas 등 주요 AI 라이브러리는 ARM64(aarch64)용 wheel도 제공한다. LangChain은 순수 Python이라 아키텍처와 무관하다. 도장콕에서 사용하는 핵심 의존성은 모두 ARM64 wheel을 지원하므로, ARM64 환경에서도 컴파일 없이 빠른 설치가 가능하다.

> **참고:** [Using Alpine can make Python Docker builds 50x slower](https://pythonspeed.com/articles/alpine-docker-python/)

### 8.4 ChromaDB: `chromadb/chroma:1.0`

| 항목 | 내용 |
|------|------|
| **ARM 지원** | ✅ 1.0부터 안정화된 멀티아키텍처 |
| **선택 버전** | 1.0.x (2025.03 GA) |

**버전 비교:**

| 버전 | 릴리즈 | 특징 | 비고 |
|------|--------|------|------|
| **0.4.x** | 2023~2024 | Python 기반, 안정적 | 레거시, 지원 축소 예정 |
| **0.5.x** | 2024 후반 | 필터링/결과 순서 변경 | 마이그레이션 필요 |
| **1.0.x** | 2025.03 | Rust 재작성, 성능 향상 | GA 버전, 권장 |

**0.4.x vs 1.0.x 주요 차이:**

| 항목 | 0.4.x | 1.0.x |
|------|-------|-------|
| **코어 엔진** | Python | Rust (성능 향상) |
| **인증** | 내장 구현 제공 | 외부 구현 필요 |
| **데이터 경로** | `/chroma/chroma` | `/data` |
| **API 안정성** | deprecated 다수 | 안정화 |

**1.0.x 선택 이유:**
- Rust 재작성으로 쿼리/인덱싱 성능 개선
- GA 버전으로 API 안정화, breaking change 위험 낮음
- 0.4.x는 지원이 점차 축소될 가능성

> 단, 1.0.x는 인증 구현이 제거되어 별도 설정이 필요하다. 도장콕은 내부 네트워크에서 운영하므로 영향 없음.

**출처:** [ChromaDB Migration Guide](https://docs.trychroma.com/docs/overview/migration)

---

도장콕의 RAG 파이프라인은 계약서/체크리스트 문서를 벡터화하여 검색한다. 예상 문서 규모는 10만 건 이하 수준으로, 분산 처리가 필요한 대규모 워크로드가 아니다.

AI Server가 LangChain을 사용하므로, LangChain 네이티브 통합을 지원하는 ChromaDB를 선택했다. 단일 노드로 충분한 규모에서 Milvus나 Weaviate 같은 분산 DB는 운영 복잡도만 높인다.

**대안 검토:**

| 대안 | 장점 | 미선택 이유 |
|------|------|------------|
| **Qdrant** | Rust 네이티브, 50M+ 벡터 고성능 | 10만 건 규모에 과잉, 운영 복잡도 증가 |
| **LanceDB** | Rust 네이티브, 임베디드/엣지 최적화 | LangChain 통합 성숙도 낮음 |
| **Pinecone** | 관리형, 자동 스케일링 | SaaS 비용 ($70+/월), 계약서 데이터 외부 전송 |
| **pgvector** | SQL 친숙, PostgreSQL 확장 | MySQL 사용 중 → DB 이원화 부담 |
| **Weaviate** | GraphQL API, 모듈식 | 분산/멀티테넌트 기능 과잉 |
| **Milvus** | 대규모 분산 처리 | Kubernetes 의존, 10만 건에 과잉 |

ChromaDB 1.0도 Rust로 재작성되어 4x 성능 향상을 얻었다. 10만 건 이하 규모에서는 Qdrant/LanceDB와 체감 차이가 없고, LangChain 통합이 가장 성숙하다. 규모가 1000만 건을 넘으면 Qdrant 마이그레이션을 검토한다.

셀프호스팅으로 비용이 0이고, 계약서 데이터가 외부로 나가지 않는다.

### 8.5 vLLM: `vllm/vllm-openai:v0.4.0`

| 항목 | 내용 |
|------|------|
| **ARM 지원** | ❌ x86_64 + CUDA 전용 |
| **API** | OpenAI 호환 |

도장콕은 기능별로 특화된 응답이 필요하다. 체크리스트 생성, 계약서 해설, 리스크 검증은 각각 다른 톤과 형식을 요구한다. 하나의 base 모델에 여러 LoRA 어댑터를 붙여 기능별로 전환하는 방식을 채택했다.

| 기능 | 어댑터 | 역할 |
|------|--------|------|
| 체크리스트 생성 | `checklist-lora` | 구조화된 항목 출력 |
| 계약서 해설 | `contract-lora` | 쉬운 설명 톤 |
| 리스크 검증 | `risk-lora` | 경고/주의 강조 |

vLLM은 요청별로 어댑터를 선택할 수 있어 이 구조에 적합하다.

```python
# LangChain에서 어댑터 선택
ChatOpenAI(base_url="...", model="checklist-lora")
```

**대안 검토:**

| 대안 | 미선택 이유 |
|------|------------|
| TGI (HuggingFace) | 멀티 LoRA 어댑터 지원 제한적 |
| ollama | 프로덕션 스케일링 한계, API 비표준 |
| llama.cpp | GPU 최적화 부족, 처리량 낮음 |

> LoRA 없이도 서비스는 동작한다. 단, 품질 목표 달성에는 어댑터가 필요할 것으로 예상한다.

**출처:** [vLLM LoRA Docs](https://docs.vllm.ai/en/stable/features/lora/)

---

## 9. 리소스 할당

### 9.1 목표 수치

**목표: MVP 대비 4배 성장을 견딜 수 있는 구조**

| 항목 | MVP (1단계) | 컨테이너 | 배율 |
|------|------------|----------|------|
| **CCU** | 50명 | 200명 | 4x |
| **QPS** | 100 | 400 | 4x |

**왜 4배인가?**

MVP 목표(CCU 50)는 "시장 가능성이 있는가?"에 대한 답이다. 컨테이너 단계의 목표는 "MVP가 성공했을 때 버틸 수 있는가?"다.

4배는 업계 표준 "헤드룸"(20-50%)과 다른 개념이다. 헤드룸은 일상적 스파이크 대비 버퍼지만, 4배는 **MVP 성공 후 자연스러운 성장 구간을 커버하는 여유분**이다.

| 시나리오 | 예상 배율 | 4배로 대응 가능? |
|---------|----------|-----------------|
| 자연 성장 (입소문) | 1.5-2x | ✅ 여유 있음 |
| 미디어 노출 (기사, 커뮤니티) | 2-4x | ✅ 대응 가능 |
| 바이럴 (SNS 화제) | 10x+ | ❌ 오토스케일링 필요 |

4배는 "바이럴까지 버티겠다"가 아니라, **"자연 성장 + 미디어 노출 구간에서 안정적으로 운영하고, 그 사이에 다음 단계 인프라를 준비할 시간을 확보한다"**는 의미다.

> MVP 목표 상세 근거: [1단계-빅뱅배포.md](../../1단계-빅뱅배포.md)

### 9.2 컨테이너별 리소스

| 서비스 | Memory | vCPU | 인스턴스 | 산정 근거 |
|--------|--------|------|----------|----------|
| `frontend` | 1GB | 1 | m7g.medium (1 vCPU, 4GB) | SSR 렌더링 |
| `backend` | 2GB | 1 | m7g.medium (1 vCPU, 4GB) | JVM RSS + GC |
| `ai-server` | 1GB | 2 | n2d-standard-2 (2 vCPU, 8GB) | 오케스트레이션 |
| `mysql` | 2GB | 1 | m7g.medium (1 vCPU, 4GB) | Buffer Pool 1GB |
| `redis` | 512MB | 1 | m7g.medium (1 vCPU, 4GB) | 토큰 + 캐싱 |
| `mongodb` | 2GB | 1 | m7g.medium (1 vCPU, 4GB) | 채팅 메시지 |
| `chromadb` | 4GB | 2 | n2d-standard-2 (2 vCPU, 8GB) | 벡터 인덱스 |
| `vllm` | 16GB | 4 | g2-standard-4 + T4 (4 vCPU, 16GB + GPU) | 모델 + KV cache |

> 컨테이너 메모리 제한은 서비스 요구량 기준. 인스턴스 실제 사양이 더 크므로 여유분 존재.

### 9.3 인스턴스 타입 선택 근거

**전 서비스 m계열(non-burstable) 선택**

t계열(burstable)은 비용 효율적이지만 크래딧 소진 시 성능이 급락한다. 도장콕은 현재 단계에서 다음 이유로 전 서비스 m계열을 선택했다:

1. **일관된 성능 보장**: 크래딧 모니터링 없이 예측 가능한 성능
2. **운영 단순화**: 서비스별로 t/m 구분하는 복잡도 제거
3. **비용 대비 안정성**: CCU 200 규모에서 t/m 비용 차이는 월 수십 달러 수준

**향후 t계열 전환 검토 (CCU 1,000 이상):**

t계열과 m계열의 비용 손익분기점은 **CPU 사용률 42.5%**다. CPU 사용률이 42.5% 미만이면 t계열이 더 경제적이다.

CCU 1,000 이상으로 성장하면 Stateless 서비스(frontend, backend, ai-server)는 수평 확장으로 인스턴스 수가 증가한다. 인스턴스당 부하가 분산되어 개별 CPU 사용률이 42.5% 미만으로 떨어질 가능성이 높다. 이 시점에 t계열 전환으로 비용 최적화를 검토한다.

> 출처: [M5 vs. T3: How to Choose the Right Amazon EC2 Instance](https://www.apptio.com/blog/ec2-m5-vs-t3/)

### 9.4 서비스별 산정 상세

리소스 산정은 **요청 흐름**을 따라 진행한다:

```
사용자 → Frontend (SSR) → Backend (API) → MySQL/Redis/MongoDB
                                    ↓
                              AI Server → ChromaDB → vLLM
```

각 서비스의 메모리/CPU는 "동시 요청 수 × 요청당 리소스"에서 역산했다.

---

#### 웹 레이어

##### Frontend (1GB × N개)

```
CCU 200 × SSR 30% = 60 동시 SSR 요청
60 × 50MB = 3GB peak
→ 컨테이너 1GB × 3개로 분산
```

**SSR 비율 30% 산정:**

도장콕의 페이지별 렌더링 전략에서 역산했다.

| 렌더링 | 페이지 | 예상 트래픽 비중 |
|--------|--------|-----------------|
| **SSG** | 랜딩, 소개, 약관, 온보딩 | ~40% |
| **ISR** | 매물 목록 | ~20% |
| **SSR** | 매물 상세, 체크리스트, 집노트 | ~30% |
| **CSR** | 마이페이지, 설정 | ~10% |

- 랜딩/소개 페이지가 전체 트래픽의 상당 부분 (첫 방문, 이탈)
- 핵심 기능(체크리스트, 집노트)은 로그인 후 사용 → 전체 대비 비중 낮음
- 매물 상세는 SSR이지만, ISR 캐시 히트 시 SSR 건너뜀

> 실측 후 조정 대상. 초기에는 보수적으로 30% 가정.

**기타 가정:**

| 가정 | 값 | 근거 |
|------|-----|------|
| 요청당 메모리 | 50MB | Next.js SSR 시 React 트리 + 데이터 페칭 메모리. Vercel 문서 기준 일반적인 수치 |
| 컨테이너 크기 | 1GB | 작은 단위로 유지해야 복제/롤링 업데이트가 빠름. 장애 시 영향 범위 최소화 |

Frontend는 API 호출 시 Backend로 요청을 전달한다.

##### Backend (2GB)

```
JVM RSS        ~1.3GB
안전 마진      +700MB
───────────────────
컨테이너 제한   2GB
```

> **RSS(Resident Set Size)란?** 프로세스가 실제로 물리 메모리에 점유하는 크기. JVM의 경우 Heap + Metaspace + 스레드 스택 + NIO 버퍼 등을 모두 포함한 값이다. `-Xmx`로 설정하는 Heap 크기와 다르다.

**RSS 구성:**

| 영역 | 크기 | 설명 |
|------|------|------|
| Heap | 512MB | Spring Boot + JPA 운영 |
| Metaspace | ~150MB | 클래스 메타데이터 |
| 스레드 스택 | ~50MB | 50 스레드 × 1MB |
| NIO/기타 | ~100MB | 네트워크 버퍼 |
| GC 오버헤드 | ~500MB | G1GC 마킹, 리전 관리 |

권장 JVM 옵션:
```bash
java -Xms512m -Xmx512m -XX:+UseContainerSupport -jar app.jar
```

Backend는 데이터 조회 시 MySQL을, 세션/캐시는 Redis를, AI 기능은 AI Server를 호출한다.

---

#### 데이터 레이어

##### MySQL (2GB, Buffer Pool 1GB)


**사용 시나리오:**
- 사용자는 이사 준비 기간(1-2주) 동안 서비스 이용
- 하루에 체크리스트 생성 1건 또는 쉬운 계약서 분석 1건
- 인당 일 1-2건 저장

**1건 크기 추정:**

| 데이터 | 크기 | 비고 |
|--------|------|------|
| 체크리스트 JSON | ~10KB | 항목 20-30개 + 메타데이터 |
| 쉬운 계약서 텍스트 | ~50KB | 계약서 해설 + 리스크 분석 결과 |
| 메타데이터/인덱스 | ~40KB | 타임스탬프, FK, 인덱스 오버헤드 |
| **합계** | ~100KB | 실측 후 조정 필요 |

**쉬운 계약서 50KB 산정 근거:**

[AI Hub 계약 법률 문서 서식 데이터](https://aihub.or.kr/aihubdata/data/view.do?dataSetSn=71834) 기준:
- 10,215건 계약 문서, 총 96.5MB → 평균 ~10KB/건 (라벨링 포함)
- 부동산 임대 계약서 카테고리 포함, 섹션/조문 단위 라벨링 있음

| 항목 | 추정 | 산정 방식 |
|------|------|----------|
| 원본 계약서 (OCR 결과) | ~5KB | AI Hub 평균 기준 |
| 조항별 해설 | ~20KB | 원문의 3-4배 |
| 리스크 분석 | ~10KB | 리스크 항목 + 설명 |
| JSON 오버헤드 | ~5KB | 구조화 저장 |
| **합계** | ~40KB | 보수적으로 50KB 적용 |

> 실측 후 조정 대상. AI Hub 데이터셋 샘플 기반 검증 필요.

**Buffer Pool 계산:**

```
일 저장량: 200-400건 (CCU 200 × 인당 1-2건)
30일 누적: 6,000-12,000건 × 100KB = 600MB-1.2GB
InnoDB 페이지 오버헤드: ×1.6 → ~1-2GB (전체 워킹셋)

Buffer Pool 1GB 구성:
- 최근 7일 핫 데이터: ~300MB
- 인덱스 캐시: ~200MB
- 쿼리 버퍼/오버헤드: ~500MB
```

전체 워킹셋(~2GB)을 다 캐시하지 않는다. 최근 데이터 + 인덱스만 캐시해도 대부분의 쿼리는 메모리에서 처리된다.

##### Redis (512MB)

로그인 토큰 관리와 단순 캐싱에 사용한다. 세션 데이터 크기가 작고 TTL이 짧아 512MB로 충분하다.

##### MongoDB (2GB)

채팅 메시지 저장에 사용한다. 문서 기반 구조가 메시지 히스토리 저장에 적합하다.

---

#### AI 레이어

AI 기능은 Backend에서 AI Server를 호출하면서 시작된다.

##### AI Server (1GB)

AI Server는 LangChain 기반 오케스트레이터다. 모델을 직접 로딩하지 않고, ChromaDB에서 벡터 검색 후 vLLM에 추론을 요청한다. 메모리 사용량이 낮아 1GB로 충분하다.

##### ChromaDB (4GB)

RAG 파이프라인의 참조 문서를 벡터화한다.

**벡터화 대상 (논의 중):**

현재 논의되고 있는 벡터화 대상은 표준 임대차계약서 조항, 주택임대차보호법 조문, 관련 판례, 사용자 FAQ 등이다. 최종 범위는 AI 팀과 협의 후 확정 예정이며, 10만 건 이하 규모로 예상한다.

> 사용자 데이터(체크리스트, 계약서 분석 결과)는 벡터화 대상이 아니다. MySQL에 저장.

**임베딩 모델:**

768차원은 `sentence-transformers` 한국어 모델 또는 OpenAI `text-embedding-ada-002` 기준이다. 모델 선택에 따라 달라질 수 있음.

**메모리 계산:**

```
벡터 데이터: 10만 × 768 × 4byte = ~300MB
HNSW 인덱스: ~600MB (벡터의 약 2배)
메타데이터: ~100MB
쿼리 버퍼: ~500MB
───────────────────
합계: ~1.5GB → 안전 마진 포함 4GB
```

**왜 안전 마진이 ~2.5배(1.5GB → 4GB)나 되는가?**

ChromaDB가 사용하는 HNSW(Hierarchical Navigable Small World) 인덱스는 그래프 기반 근사 최근접 이웃 알고리즘이다. 이 알고리즘의 메모리 특성상 정적 계산만으로는 실제 사용량을 예측하기 어렵다.

1. **그래프 구조 오버헤드**: HNSW는 각 벡터마다 여러 레이어의 이웃 연결 정보를 저장한다. 문서 수가 늘어날수록 연결 그래프가 복잡해지고, 이론적 계산보다 20-50% 더 많은 메모리를 사용할 수 있다.

2. **동시 쿼리 시 임시 메모리**: 벡터 검색 쿼리마다 탐색 경로를 추적하는 임시 자료구조가 생성된다. CCU 200 기준으로 동시에 여러 RAG 쿼리가 들어오면, 각 쿼리가 수십 MB의 임시 메모리를 점유한다. 피크 시 동시 쿼리 10건이면 ~500MB가 추가로 필요하다.

3. **메모리 파편화**: 장시간 운영 시 벡터 추가/삭제가 반복되면 메모리 파편화가 발생한다. Go/Rust 런타임의 GC가 파편화를 완전히 해소하지 못해, 실제 사용량보다 할당량이 커진다.

4. **인덱스 리빌드**: ChromaDB는 특정 조건에서 인덱스를 리빌드한다. 이 과정에서 기존 인덱스와 새 인덱스가 잠시 공존하며, 일시적으로 2배 가까운 메모리가 필요할 수 있다.

벡터 DB는 OOM으로 죽으면 인덱스 복구에 시간이 걸리고, 그 동안 RAG 파이프라인 전체가 멈춘다. MySQL처럼 Buffer Pool 크기를 정밀하게 계산하기보다, 넉넉한 마진을 두고 모니터링 후 조정하는 전략이 현실적이다.

##### vLLM (T4 16GB)

**모델 후보:**

도장콕은 임대차계약서 해설, 체크리스트 생성 등 한국어 문서를 다룬다. 한국어 특화 모델이 적합하다.

**T4 16GB에서 양자화 없이 구동 가능:**

| 모델 | 크기 | VRAM | 특징 |
|------|------|------|------|
| Polyglot-Ko-5.8B | 5.8B | ~12GB | EleutherAI Korea, 한국어 사전학습 |
| KoAlpaca-Polyglot-5.8B | 5.8B | ~12GB | Polyglot 기반 instruction tuning |
| KULLM-Polyglot-5.8B | 5.8B | ~12GB | 고려대, Polyglot 기반 |

**T4에서 양자화 필요:**

| 모델 | 크기 | VRAM (fp16) | 특징 |
|------|------|-------------|------|
| SOLAR-10.7B | 10.7B | ~22GB | Upstage, 한국어 성능 우수 |
| Qwen-7B | 7B | ~14GB | 다국어, 한국어 성능 양호 |
| EXAONE-7.8B | 7.8B | ~16GB | LG AI, 상업적 이용 제한 |

**예시 모델 선정 기준:**

| 기준 | 이유 |
|------|------|
| T4 16GB 양자화 없이 구동 | 추론 품질 유지, 운영 단순화 |
| 한국어 사전학습/튜닝 | 계약서 용어 이해도 |
| 상업적 이용 가능 | 서비스 운영 |
| vLLM 지원 | LoRA 어댑터 활용 |

이 문서에서는 리소스 산정을 위해 **Polyglot-Ko-5.8B**를 가정했다. 최종 모델은 AI 팀의 품질 테스트 후 결정.

**vLLM 파라미터:**

| 파라미터 | 값 | 근거 |
|----------|-----|------|
| max_model_len | 2048 | 임대차계약서 텍스트 ~1000-1500 토큰 + 프롬프트. 2048이면 충분 |
| max_num_seqs | 2 | T4 16GB에서 5.8B 모델 + KV cache 고려. 보수적 설정 |

**메모리 계산 (Polyglot-Ko-5.8B 기준):**

```
모델 가중치 (float16)  ~12GB
KV cache               ~2GB
───────────────────
합계                   ~14GB (T4 16GB 중 87%)
```

> **KV Cache란?** Transformer 모델이 토큰을 생성할 때, 이전 토큰들의 Key-Value 벡터를 캐시해두는 메모리 영역. 매 토큰 생성마다 전체 시퀀스를 다시 계산하지 않아도 되어 추론 속도가 빨라진다. 시퀀스 길이와 배치 크기에 비례해 증가한다.

5.8B 모델은 T4 16GB에서 여유가 적다. 동시 처리 수(max_num_seqs)를 2로 낮춰 OOM을 방지한다.

> 여유가 부족하면 L4 (24GB) 업그레이드 또는 양자화(INT8) 검토

---

#### AI 병목 검토

도장콕의 AI 기능은 "쉬운 계약서"와 "체크리스트 생성" 두 가지다.

| 기능 | 예상 사용량 | SLA |
|------|------------|-----|
| 쉬운 계약서 | 하루 1회/인 | 5분 |
| 체크리스트 생성 | 하루 1회/인 | 30초 |

```
CCU 200 × 일 2회 AI 호출 = 일 400건
피크 8시간 집중 → 시간당 50건 → 분당 ~0.8건
```

**쉬운 계약서 (5분 SLA):**

사용자가 부동산 현장에서 계약서를 촬영하고 분석을 요청하는 시나리오다. 현장에서 5분 대기는 허용 가능한 범위로 판단했다. OCR → 벡터 검색 → LLM 추론 전체 파이프라인이 5분 내에 완료되어야 한다.

**체크리스트 생성 (30초 SLA):**

매물 정보 입력 후 체크리스트를 생성하는 시나리오다. 30초 이상 걸리면 사용자가 이탈할 수 있어 더 짧은 SLA를 설정했다.

**T4 1장으로 충분한가?**

분당 0.8건 수준이면 T4 1장(max_num_seqs=2)으로 SLA 충족 가능하다. 다만 피크 시간에 동시 요청이 몰리면 큐잉이 발생할 수 있다. 초기에는 T4 1장으로 운영하고, 큐 대기 시간 모니터링 후 GPU 추가를 검토한다.

### 9.5 스케일링 전략

**확장 트리거:**

| 지표 | 임계값 | 액션 |
|------|--------|------|
| CPU 사용률 | 70% 지속 | Stateless 컨테이너 복제 |
| Memory 사용률 | 80% 도달 | 원인 분석 후 확장 |
| API p95 latency | 3초 초과 | 병목 구간 확인 |
| AI 큐 대기 | 10건 초과 | GPU 추가 검토 |

**AI 서비스 SLA:**

| 기능 | SLA | 근거 |
|------|-----|------|
| 쉬운 계약서 (OCR+RAG+LLM) | **5분** | 현장 대기 허용 범위 |
| 체크리스트 생성 | 30초 | 사용자 체감 품질 |

---

## 10. 환경변수 목록

### 10.1 Backend (Spring Boot)

| 변수명 | 설명 | 예시 |
|--------|------|------|
| `SPRING_DATASOURCE_URL` | DB 연결 | `jdbc:mysql://...` |
| `SPRING_DATASOURCE_USERNAME` | DB 사용자 | `dojangkok` |
| `SPRING_DATASOURCE_PASSWORD` | DB 비밀번호 | (secret) |
| `REDIS_HOST` | Redis 호스트 | `redis` |
| `AI_SERVER_URL` | FastAPI 주소 | `http://ai-server:8100` |

### 10.2 AI Server (FastAPI)

| 변수명 | 설명 | 예시 |
|--------|------|------|
| `VLLM_BASE_URL` | vLLM 서버 주소 | `http://vllm:8001/v1` |
| `CHROMA_HOST` | ChromaDB 호스트 | `chromadb` |
| `CHROMA_PORT` | ChromaDB 포트 | `8000` |

### 10.3 vLLM

| 변수명 | 설명 | 예시 |
|--------|------|------|
| `MODEL_NAME` | 베이스 모델 | `EleutherAI/polyglot-ko-5.8b` |
| `GPU_MEMORY_UTILIZATION` | GPU 메모리 사용률 | `0.9` |

---

## 11. Dockerfile 예시

### 11.1 Frontend (Next.js SSR)

```dockerfile
FROM --platform=linux/arm64 node:20-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM --platform=linux/arm64 node:20-alpine
WORKDIR /app
COPY --from=builder /app/.next ./.next
COPY --from=builder /app/node_modules ./node_modules
COPY --from=builder /app/package.json ./
COPY --from=builder /app/public ./public
EXPOSE 3000
CMD ["npm", "start"]
```



### 11.2 Backend (Spring Boot)

```dockerfile
FROM --platform=linux/arm64 gradle:8.5-jdk21 AS builder
WORKDIR /app
COPY . .
RUN gradle build -x test

FROM --platform=linux/arm64 amazoncorretto:21-alpine
WORKDIR /app
COPY --from=builder /app/build/libs/*.jar app.jar
EXPOSE 8080
ENTRYPOINT ["java", "-Xms512m", "-Xmx512m", "-XX:+UseContainerSupport", "-jar", "app.jar"]
```

### 11.3 AI Server (FastAPI)

```dockerfile
FROM --platform=linux/arm64 python:3.11-slim

WORKDIR /app

RUN apt-get update && apt-get install -y \
    build-essential \
    && rm -rf /var/lib/apt/lists/*

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .
EXPOSE 8100
CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8100"]
```

---

