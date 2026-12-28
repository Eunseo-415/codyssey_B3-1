# Codyssey – VPC 기반 웹 서비스 인프라 구축 (AWS)

VPC로 격리된 네트워크를 직접 구성하고, Public Subnet의 EC2에 Nginx를 배포해 외부에서 접속 가능한 웹 서비스를 만들었다.
보안 그룹과 IAM 최소권한을 적용했고, 진행 중 발생한 권한·통신 오류를 로그와 증상 근거로 분석해 해결했다.

| 항목 | 내용 |
|---|---|
| 작업일 | 2026-12-28 (계정·IAM 준비 2026-11-24 ~ 11-26) |
| 리전 | `ap-southeast-2` (시드니) — [제약사항 참고](#-과제-제약사항과-다르게-진행한-부분) |
| 작업 주체 | IAM 사용자 `codyssey-lab` (최소권한 정책, AWS CLI) |
| 외부 접속 검증 방식 | **(A) 브라우저로 `http://<퍼블릭IP>` 접속** |
| 접속 정보 | `http://43.220.2.159` (실습 종료 후 리소스 삭제로 현재는 접속 불가) |

---

## 📁 제출물

| 결과물 | 파일 |
|---|---|
| 아키텍처 다이어그램 | [`docs/architecture.png`](docs/architecture.png) |
| 웹 서비스 외부 접속 증빙 | 이 README의 [5. 외부 접속 검증](#5-외부-접속-검증-방식-a) |
| 트러블슈팅 보고서 | [`docs/troubleshooting.md`](docs/troubleshooting.md) |
| 리소스 정리 체크리스트 | [`docs/cleanup-checklist.md`](docs/cleanup-checklist.md) |
| (참고) 구축 CLI 명령어 해설 | [`docs/aws-cli-infra-setup.md`](docs/aws-cli-infra-setup.md) |
| (참고) 정리 CLI 명령어 해설 | [`docs/aws-cli-cleanup.md`](docs/aws-cli-cleanup.md) |

---

## 🏗 아키텍처

![architecture](docs/architecture.png)

### 생성한 리소스

| 리소스 | 이름 (Name 태그) | ID | 주요 설정 |
|---|---|---|---|
| VPC | `codyssey-vpc` | `vpc-0f1a4f350a882b482` | `10.0.0.0/16`, DNS 호스트 이름 활성화 |
| Subnet | `codyssey-public-subnet` | `subnet-04ffa529bf6f00afc` | `10.0.1.0/24`, `ap-southeast-2a`, 퍼블릭 IPv4 자동 할당 |
| Internet Gateway | `codyssey-igw` | `igw-0ce1a39ce7c5d63cc` | `codyssey-vpc`에 Attached |
| Route Table | `codyssey-public-rt` | `rtb-052c03bd5a5a1c76b` | `0.0.0.0/0 → igw`, Subnet 명시적 연결 |
| Security Group | `codyssey-web-sg` | `sg-080864d3c2e394869` | 80 ← `0.0.0.0/0`, 22 ← 내 IP/32 |
| Key Pair | `codyssey-key` | – | 로컬 `~/.ssh/codyssey-key.pem` (권한 400, 저장소에 포함하지 않음) |
| EC2 | `codyssey-web` | `i-048671ee6fac25ee6` | t3.micro, Amazon Linux 2023, EBS 8GiB, Nginx |

### 트래픽 흐름 (외부 → 웹 서버)

```
브라우저 ─(http://43.220.2.159:80)→ Internet Gateway → Route Table(0.0.0.0/0 → IGW)
        → Public Subnet → Security Group(80 허용) → EC2 Nginx → 200 OK
```

외부 요청이 EC2 웹 서버까지 도달하려면 아래 4가지가 **모두** 필요하다. 하나라도 빠지면 접속이 실패한다.

| 조건 | 역할 | 빠지면 |
|---|---|---|
| IGW가 VPC에 연결 | VPC와 인터넷을 잇는 출입구 | 인터넷과 단절 → 타임아웃 |
| 라우트 `0.0.0.0/0 → IGW` + 서브넷 연결 | 외부 목적지 트래픽을 IGW로 보내는 이정표. 이 경로가 있어야 **Public** Subnet | 응답이 밖으로 못 나감 → 타임아웃 |
| 인스턴스 퍼블릭 IP | 외부에서 찾아올 주소 (서브넷 자동 할당 설정) | 접속할 주소 자체가 없음 |
| SG 인바운드 80 허용 | 인스턴스 앞 방화벽에서 HTTP 통과 | 방화벽 차단 → 타임아웃 |
| (+) Nginx 실행 | 80 포트에서 요청을 받아 응답하는 프로그램 | `Connection refused` |

---

## 1. 네트워크 구성

### VPC 1개 — `10.0.0.0/16`
![vpc](docs/images/01-vpc-console.png)

### Public Subnet 1개 — `10.0.1.0/24`, 퍼블릭 IPv4 자동 할당 `예`
![subnet](docs/images/02-subnet-console.png)

### Internet Gateway를 VPC에 연결 — 상태 `Attached`
![igw](docs/images/03-igw-console.png)

### Route Table — `0.0.0.0/0 → igw-0ce1a39ce7c5d63cc` (활성)
![route-table-routes](docs/images/04-route-table-routes.png)

### Route Table ↔ Public Subnet 명시적 연결
![route-table-assoc](docs/images/05-route-table-subnet-assoc.png)

CLI 조회 결과 (`aws ec2 describe-route-tables`)
![cli-route-table](docs/images/11-cli-route-table.png)

### 인스턴스 아웃바운드 통신 — 인스턴스 내부에서 `curl -I https://example.com` → `HTTP/2 200`
프롬프트가 `[ec2-user@ip-10-0-1-101 ~]$`인 것으로 인스턴스 내부 실행임을 확인할 수 있다.
![outbound](docs/images/17-ec2-outbound-curl.png)

---

## 2. 컴퓨트 및 웹 서버 배포

### Public Subnet에 EC2 1대 — `codyssey-web`, t3.micro, 실행 중
![ec2-summary](docs/images/09-ec2-console-summary.png)
![ec2-detail](docs/images/08-ec2-console-detail.png)

### SSH 접속 + Nginx 설치
```bash
ssh -i ~/.ssh/codyssey-key.pem ec2-user@43.220.2.159
sudo dnf install -y nginx
sudo systemctl enable --now nginx
```
![ssh-nginx-install](docs/images/14-ssh-login-nginx-install.png)

### Nginx 실행 상태 — `active (running)`
![nginx-status](docs/images/15-nginx-status.png)

### 인스턴스 내부 `curl -I http://localhost` → `HTTP/1.1 200 OK`
![curl-localhost](docs/images/16-curl-localhost-200.png)

---

## 3. 접근 제어 (Security Group)

| 방향 | 프로토콜/포트 | 소스 | 이유 |
|---|---|---|---|
| Inbound | TCP 80 | `0.0.0.0/0` | 웹 서비스는 누구나 접속 가능해야 함 |
| Inbound | TCP 22 | `<내 공인 IP>/32` | 관리용 SSH는 학습자 IP 1개만 허용 |
| Outbound | 전체 | `0.0.0.0/0` | 기본값 (패키지 설치·아웃바운드 통신용) |

- `0.0.0.0/0`에 대해 전체 포트(0-65535)를 여는 규칙은 만들지 않았다.
- SG는 **Stateful**이라 인바운드로 허용된 요청의 응답은 별도 규칙 없이 나간다.

![sg-cli](docs/images/06-sg-cli.png)
![sg-console](docs/images/07-sg-console.png)

---

## 4. 권한 (IAM 최소권한)

### 구성
- IAM 사용자 **`codyssey-lab` 1개**만 사용했고, 모든 리소스 생성·삭제를 이 사용자의 액세스 키로 AWS CLI에서 수행했다.
- 연결된 정책은 고객 관리형 정책 **`codyssey-lab-ec2-vpc-policy` 1개** (직접 연결). `AdministratorAccess`는 부여하지 않았다.

![iam-user-permissions](docs/images/19-iam-user-permissions.png)

### 정책 설계

| Statement | 허용 범위 | 조건 |
|---|---|---|
| `ReadOnly` | `ec2:Describe*`, `ec2:Get*` (조회만) | 없음 |
| `LabNetworkComputeOnly` | VPC·Subnet·IGW·Route Table·SG·Key Pair·EC2·EIP·EBS 의 **생성·연결·태그·삭제에 필요한 Action만 개별 나열** | `aws:RequestedRegion = ap-southeast-2` |

- 변경 권한은 와일드카드(`ec2:*`) 대신 필요한 Action만 적었다.
- 리소스 정리용 Delete/Terminate/Detach/Release 권한도 포함했다. 이게 없으면 실습 후 리소스를 지울 수 없다.
- 리전 조건으로 프로젝트 리전 밖에서는 리소스를 만들 수 없게 했다.
- S3, RDS, IAM 등 실습과 무관한 서비스 권한은 넣지 않았다.

![policy-json-1](docs/images/20-iam-policy-json-1.png)
![policy-json-2](docs/images/21-iam-policy-json-2.png)

### 검증
작업 주체 확인 (`aws sts get-caller-identity` → `user/codyssey-lab`)
![caller-identity](docs/images/10-cli-vpc-subnet-igw.png)

실습과 무관한 S3 → **AccessDenied** (`no identity-based policy allows the s3:ListAllMyBuckets action`)
![s3-denied](docs/images/22-s3-access-denied.png)

### Security Group vs IAM

| 구분 | Security Group | IAM |
|---|---|---|
| 통제 대상 | **네트워크 트래픽** (패킷) | **AWS API 호출** (콘솔·CLI에서 하는 행동) |
| 질문 | "이 서버의 80 포트에 누가 들어올 수 있나?" | "이 사용자가 EC2를 만들거나 지울 수 있나?" |
| 적용 위치 | 인스턴스(ENI) 앞 | 사용자·역할(자격 증명) |
| 최소 권한 적용 | 필요한 포트만, 필요한 소스만 | 필요한 Action만, 필요한 리전만 |

둘 다 **"필요한 것만 연다"** 는 같은 원칙이다. 서버가 노출되거나 액세스 키가 유출되더라도 피해 범위를 최소화하기 위해서다.

---

## 5. 외부 접속 검증 (방식 A)

- **선택 방식**: (A) 브라우저로 `http://<퍼블릭IP>` 접속
- **접속 URL**: `http://43.220.2.159`
- **결과**: Nginx 기본 페이지 `Welcome to nginx!` 정상 표시

![browser](docs/images/18-browser-external-access.png)

---

## 6. 운영 안정성 (과금 방지)

2026-12-28 실습 종료 후 생성의 역순으로 모든 리소스를 정리했다 (최종 확인: EC2 `terminated`, EBS·EIP·NAT·IGW·VPC 잔존 없음). 정리 근거는 [`docs/cleanup-checklist.md`](docs/cleanup-checklist.md).

**과금이 발생하는 대표 요인**
- EC2 인스턴스 실행 시간
- EBS 볼륨 (인스턴스를 **중지**해도 볼륨 요금은 계속 발생 → 정리는 **종료(Terminate)**)
- 퍼블릭 IPv4 주소, 인스턴스에 연결되지 않은 Elastic IP
- (이번 실습엔 없음) NAT Gateway, ELB/ALB, RDS

**정리 순서**: EC2(+EBS) → Key Pair → SG → Route Table → IGW(detach → delete) → Subnet → VPC
리소스 간 의존 관계 때문에 생성의 역순으로 지워야 한다. (EC2의 네트워크 인터페이스가 SG·Subnet을 사용 중이면 삭제 불가, IGW가 붙은 VPC는 삭제 불가)

---

## ⚠ 과제 제약사항과 다르게 진행한 부분

과제 제약사항은 **서울 리전(`ap-northeast-2`)** 사용과 **IAM 사용자로 콘솔 접근**을 요구한다. 실습 계정의 구조 때문에 두 조건을 그대로 지킬 수 없어 아래와 같이 진행했다. 원인 분석 과정은 [트러블슈팅 TS-1](docs/troubleshooting.md#ts-1-서울-리전에서-vpc-조회가-scp에-막힘)에 있다.

| 제약사항 | 실제 진행 | 이유 |
|---|---|---|
| 서울 리전에 생성 | 시드니(`ap-southeast-2`)에 생성 | 계정이 "Sign up for AWS (new)" 방식으로 생성되어, 조직 SCP가 프로젝트 리전(시드니) 외 리전의 EC2 API를 명시적으로 거부함 |
| IAM 사용자로 콘솔 접근 | IAM 사용자는 **CLI(액세스 키) 전용**으로 사용 | 같은 계정 유형에서는 IAM 사용자에게 콘솔 비밀번호를 부여할 수 없음 (IAM 콘솔에 "프로그래밍 방식 액세스에만 사용" 안내) |
| 루트 계정 미사용 | 루트 사용자 자체가 없음 (Builder ID로 로그인하는 프로젝트 소유자) | 프로젝트 소유자 권한은 IAM 사용자·정책 생성과 결과 확인(콘솔 조회)에만 사용했고, **실습 리소스는 모두 `codyssey-lab`이 CLI로 생성·삭제** |

![iam-no-console](docs/images/ts-iam-create-user-no-console.png)
![iam-banner](docs/images/ts-iam-programmatic-only-banner.png)

---

## 🔒 보안 메모

- 저장소에 **포함하지 않은 것**: 키 페어(`.pem`), 액세스 키(`.csv`, `~/.aws/credentials`), 리소스 ID 메모 파일 → [`.gitignore`](.gitignore)
- [ ] 스크린샷의 계정 ID, 액세스 키 ID, 학습자 공인 IP 가림 처리
- [ ] 실습 종료 후 IAM 액세스 키 비활성화·삭제
