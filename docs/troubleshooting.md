# 트러블슈팅 보고서

실습 중 실제로 발생한 문제 3건을 **증상 → 가설 → 검증 → 조치 → 결과 → 재발방지** 순서로 기록했다.

| # | 문제 | 분류 | 핵심 원인 |
|---|---|---|---|
| [TS-1](#ts-1-서울-리전에서-vpc-조회가-scp에-막힘) | 서울 리전에서 `describe-vpcs`가 거부됨 | 권한 | IAM이 아닌 **조직 SCP**의 리전 제한 |
| [TS-2](#ts-2-인프라-구축-후-브라우저-접속-실패) | 인프라 구축 후 브라우저 접속 실패 | 통신 | 80 포트에서 응답할 **웹 서버 미설치** |
| [TS-3](#ts-3-콘솔-로그인-시-계정이-정지되었다는-화면) | 콘솔 로그인 시 "계정 정지" 화면 | 계정/인증 | 프로젝트 계정이 아닌 **다른 로그인 경로**로 진입 |

---

## TS-1. 서울 리전에서 VPC 조회가 SCP에 막힘

| 항목 | 내용 |
|---|---|
| **증상** | IAM 사용자 `codyssey-lab`으로 CLI 설정 후 `aws ec2 describe-vpcs` 실행 시 `UnauthorizedOperation` 발생. 같은 사용자로 `sts get-caller-identity`는 정상 |
| **원인 가설** | ① IAM 정책에 `ec2:DescribeVpcs` 권한 누락 ② 액세스 키가 다른 사용자 것 ③ 상위(조직) 정책이 리전을 제한 |
| **검증** | ② `get-caller-identity` 결과가 `user/codyssey-lab` → 기각<br>① 정책에 `ec2:Describe*`가 있음, 그리고 오류 메시지가 **`explicit deny in a service control policy`** 로 IAM 정책이 아닌 **SCP(조직 정책)** 를 가리킴 → 기각<br>③ 계정이 "Sign up for AWS (new)" 방식이라 조직이 SCP를 자동 관리하고, 첫 프로젝트가 시드니에 생성됨을 확인. `--region ap-southeast-2`로 재시도 → **성공**, 서울(`ap-northeast-2`)은 계속 거부 → **채택** |
| **조치** | IAM 정책 조건 `aws:RequestedRegion`을 `ap-northeast-2` → `ap-southeast-2`로 수정, `aws configure set region ap-southeast-2` |
| **결과** | `create-vpc` 등 모든 리소스 생성 성공 |
| **재발 방지** | 작업 시작 전 `aws sts get-caller-identity`(누구로)와 `aws configure get region`(어디서)을 먼저 확인. 권한 오류 시 메시지에서 **어떤 정책 유형**(identity-based / SCP)이 막았는지부터 읽기 |

**배운 점** — 실제로 쓸 수 있는 권한은 **IAM이 허용한 것 ∩ SCP가 허용한 것**이다. IAM 정책이 허용해도 상위 SCP가 거부하면 무조건 막힌다. 반면 S3 거부는 `no identity-based policy allows`(정책에 없어서 생긴 암묵적 거부)로 메시지가 다르다. 오류 문구만으로 원인 계층을 구분할 수 있다.

**증빙**

서울 리전 거부 (SCP ARN 표시)
![scp-deny](images/ts1-scp-deny-seoul.png)

정책 리전 조건을 시드니로 수정
![policy-region](images/21-iam-policy-json-2.png)

시드니에서 VPC 생성·조회 성공
![vpc-success](images/10-cli-vpc-subnet-igw.png)

---

## TS-2. 인프라 구축 후 브라우저 접속 실패

| 항목 | 내용 |
|---|---|
| **증상** | VPC~EC2 구축(CLI 0~9단계) 완료 후 브라우저에서 `http://43.220.2.159` 접속 시 페이지가 열리지 않음 |
| **원인 가설** | ① 인스턴스에 웹 서버(Nginx)가 없음 ② 브라우저가 `https://`로 자동 전환 (443 미개방) ③ SG 80 규칙·라우팅·IGW 누락 |
| **검증** | ③ SSH(22) 접속 **성공** → IGW 연결, `0.0.0.0/0` 라우트, 퍼블릭 IP, SG가 모두 정상 동작함을 확인. `describe-route-tables`·SG 규칙 출력에서도 80/0.0.0.0/0, `0.0.0.0/0 → igw` 확인 → 기각<br>① 구축 스크립트는 **인프라만 생성**하고 Nginx 설치 단계가 없었음. 인스턴스에 80 포트를 듣는 프로세스가 없음 → **채택**<br>② ①을 조치한 뒤 같은 주소(`http://43.220.2.159`)로 바로 접속에 성공해 별도 원인이 아님을 확인 |
| **조치** | 인스턴스에서 `sudo dnf install -y nginx` → `sudo systemctl enable --now nginx` |
| **결과** | `systemctl status nginx` → `active (running)`, 인스턴스 내부 `curl -I http://localhost` → `200 OK`, 외부 브라우저에서 `Welcome to nginx!` 표시 |
| **재발 방지** | 배포 체크리스트에 "웹 서버 실행 확인(`systemctl status`, `curl localhost`)"을 인프라 단계와 **별도 항목**으로 추가. 다음부터는 EC2 생성 시 User Data로 Nginx 설치를 자동화 |

**배운 점** — 증상만 보면 "외부에서 안 들어옴"이지만, **SSH가 된다는 사실 하나로 네트워크 경로 전체를 정상으로 판정**할 수 있었다. 네트워크(IGW·라우팅·SG) 문제면 보통 **타임아웃**, 서버까지 도달했는데 응답할 프로세스가 없으면 **`Connection refused`** 로 오류 종류가 다르다.

**증빙**

SSH 접속 성공 후 Nginx 설치
![nginx-install](images/14-ssh-login-nginx-install.png)

Nginx 실행 확인
![nginx-status](images/15-nginx-status.png)

조치 후 외부 접속 성공
![browser](images/18-browser-external-access.png)

> 📌 (선택) 실패 화면 재현: 인스턴스에서 `sudo systemctl stop nginx` → Mac에서 `curl -I http://43.220.2.159`(Connection refused) 캡처 → `sudo systemctl start nginx` 후 200 캡처. 캡처 후 아래에 추가한다.
> <!-- ![refused](images/ts2-connection-refused.png) -->

---

## TS-3. 콘솔 로그인 시 "계정이 정지되었다"는 화면

| 항목 | 내용 |
|---|---|
| **증상** | 다음 날 작업을 이어가려 루트 이메일로 로그인 → "계정 없음". Builder ID 프로필 페이지(`aws.amazon.com/profile`)의 **Sign in to console** 클릭 시 **"계정이 정지되어 인증에 실패했습니다"**(미지급 잔액 안내) 화면 |
| **원인 가설** | ① 미납금으로 인한 정지 ② 신규 계정 보안 검토로 인한 정지 ③ 로그인 실패 반복으로 인한 잠금 ④ 프로젝트 계정이 아닌 **다른 계정/경로**로 로그인 시도 |
| **검증** | ① 콘솔 홈에 크레딧 $100 잔액, 이번 달 비용 $0 → 미납금 없음 → 기각<br>③ 2~3회 실패는 보통 일시적 제한 수준이고, 이 계정 유형은 루트 사용자가 없어 해당 시도가 이 계정에 대한 로그인으로 처리되지 않음 → 기각<br>② CLI로 권한이 필요한 실제 API(`aws ec2 describe-regions`, `describe-vpcs --region ap-southeast-2`) 호출 → **정상 응답**. 정지된 계정이면 실패해야 함 → 기각<br>④ 이 계정은 "Sign up for AWS (new)" 방식이라 로그인 경로가 **`settings.aws.com` → Projects → 프로젝트 선택**임. Builder ID 프로필 페이지의 버튼은 일반 콘솔 로그인 흐름으로 연결됨 → **채택** |
| **조치** | 시크릿 창에서 `https://settings.aws.com` 접속 → Builder ID 로그인 → Projects → `Try Catch Finally` → 콘솔 진입 |
| **결과** | 콘솔 정상 접속, 리소스 확인 가능 |
| **재발 방지** | `settings.aws.com`을 북마크해 항상 이 경로로 접속. 작업 후 Builder ID·프로젝트 세션을 모두 로그아웃해 세션 꼬임 방지 |

**배운 점** — 화면 문구("계정 정지")를 그대로 믿기 전에, **같은 계정에 대한 다른 경로(CLI)의 결과로 교차 검증**하면 진짜 원인(계정 상태 vs 로그인 경로)을 분리할 수 있다.

**증빙**

정지 안내 화면
![suspended](images/ts3-console-suspended-page.png)

진입한 페이지는 Builder ID 프로필(계정 콘솔 아님)
![builder-profile](images/ts3-builder-id-profile.png)

미납금 없음 (크레딧 $100, 사용액 $0)
![credits](images/ts3-console-home-credits.png)

---

## 기타 이슈 (간단 기록)

| 증상 | 원인 | 조치 |
|---|---|---|
| IAM 사용자 생성 시 콘솔 액세스 옵션이 없음 | 새 AWS 경험 계정에서는 IAM 사용자에 콘솔 비밀번호 부여 불가 | IAM 사용자를 CLI(액세스 키) 전용으로 사용 ([README 제약사항](../README.md#-과제-제약사항과-다르게-진행한-부분)) |
| `aws s3 ls # AccessDenied` → `Unknown options: AccessDenied` | macOS zsh는 대화형 셸에서 `#`을 주석으로 처리하지 않음 | 주석 없이 실행 / `setopt interactivecomments` |
| `curl -I https://example.com`을 Mac에서 실행 | 인스턴스가 아닌 로컬 터미널 탭에서 실행 | 프롬프트(`[ec2-user@ip-10-0-1-101 ~]$`) 확인 후 인스턴스에서 재실행 |
| SSH `Operation timed out` / `Broken pipe` | 세션 유휴 시간 초과 | 재접속 (서버 문제 아님) |
