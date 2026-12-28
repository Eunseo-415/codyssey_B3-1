# AWS CLI로 VPC ~ EC2 구축하기 (명령어 해설)

> 실습 환경: IAM 사용자 `codyssey-lab` (최소권한 정책) / 리전 `ap-southeast-2` (시드니)
> 모든 리소스는 콘솔이 아닌 **CLI(= codyssey-lab 권한)** 로 생성했다.

---

## 0. 먼저 알아둘 CLI 문법

| 문법 | 의미 | 예시 |
|---|---|---|
| `VAR=$(명령어)` | 명령어 실행 결과를 변수에 저장 | `VPC_ID=$(aws ec2 create-vpc ...)` |
| `$VAR` | 저장한 변수 값을 꺼내 씀 | `--vpc-id $VPC_ID` |
| `\` (줄 끝) | 긴 명령어를 여러 줄로 나눠 씀 (한 줄로 이어짐) | |
| `--query` | 응답 JSON에서 필요한 값만 골라냄 (JMESPath 문법) | `--query 'Vpc.VpcId'` |
| `--output text` | JSON 대신 순수 텍스트로 출력 → 변수에 넣기 좋음 | `vpc-0abc123...` |
| `--tag-specifications` | 생성과 동시에 태그(Name 등)를 붙임 → 콘솔에서 이름으로 보임 | |

**왜 변수에 저장하나?**
AWS 리소스는 생성 시 `vpc-0a1b2c...` 같은 **랜덤 ID**가 붙는다. 다음 단계에서 이 ID가 계속 필요하므로(서브넷은 어느 VPC에? 라우트는 어느 IGW로?), 매번 복사·붙여넣기하지 않고 변수로 넘긴다.

> ⚠️ 변수는 **현재 터미널 창에서만** 유지된다. 창을 닫으면 사라지므로 9단계에서 파일로 저장한다.

---

## 0. 내 공인 IP 확인

```bash
MY_IP=$(curl -s https://checkip.amazonaws.com); echo $MY_IP
```

- `checkip.amazonaws.com` : 접속한 사람의 **공인 IP**를 돌려주는 AWS 제공 주소
- `curl -s` : 진행 표시 없이(silent) 결과만 받기
- **용도**: 5단계에서 SSH(22번 포트)를 **내 IP에서만** 허용하기 위해

> 💡 집/카페/학원 등 네트워크가 바뀌면 공인 IP도 바뀐다. 그러면 SSH 접속이 안 되므로 SG 규칙을 새 IP로 다시 추가해야 한다.

---

## 1. VPC 생성

```bash
VPC_ID=$(aws ec2 create-vpc --cidr-block 10.0.0.0/16 \
  --tag-specifications 'ResourceType=vpc,Tags=[{Key=Name,Value=codyssey-vpc}]' \
  --query 'Vpc.VpcId' --output text)
aws ec2 modify-vpc-attribute --vpc-id $VPC_ID --enable-dns-hostnames
```

**무엇을 하나**
- AWS 안에 나만 쓰는 **격리된 가상 네트워크**를 만든다.

**옵션 설명**
- `--cidr-block 10.0.0.0/16` : 이 VPC가 쓸 **사설 IP 대역**
  - `/16` → 앞 16비트 고정 → `10.0.0.0 ~ 10.0.255.255` (약 65,536개 IP)
  - `10.x.x.x`는 인터넷에서 쓰지 않는 사설 대역이라 충돌 걱정이 없다
- `modify-vpc-attribute --enable-dns-hostnames` : VPC 안 인스턴스에 **퍼블릭 DNS 이름**(`ec2-xx-xx-xx-xx.ap-southeast-2.compute.amazonaws.com`)을 부여

**확인**
```bash
aws ec2 describe-vpcs --vpc-ids $VPC_ID
```

---

## 2. Public Subnet 생성

```bash
SUBNET_ID=$(aws ec2 create-subnet --vpc-id $VPC_ID --cidr-block 10.0.1.0/24 \
  --availability-zone ap-southeast-2a \
  --tag-specifications 'ResourceType=subnet,Tags=[{Key=Name,Value=codyssey-public-subnet}]' \
  --query 'Subnet.SubnetId' --output text)
aws ec2 modify-subnet-attribute --subnet-id $SUBNET_ID --map-public-ip-on-launch
```

**무엇을 하나**
- VPC 대역을 잘게 나눈 **구역(서브넷)** 을 만든다.

**옵션 설명**
- `--vpc-id $VPC_ID` : 1단계에서 만든 VPC 안에 생성
- `--cidr-block 10.0.1.0/24` : VPC 대역(10.0.0.0/16) **안의 일부**
  - `/24` → `10.0.1.0 ~ 10.0.1.255` (256개, 이 중 5개는 AWS 예약)
- `--availability-zone ap-southeast-2a` : 서브넷은 **하나의 가용영역(AZ, 물리 데이터센터 묶음)** 에 속한다
- `--map-public-ip-on-launch` : 이 서브넷에서 만드는 인스턴스에 **퍼블릭 IP를 자동 할당**
  - 이게 없으면 인스턴스는 사설 IP만 가져서 외부에서 찾아올 주소가 없다

> 📌 **이 시점엔 아직 "Public" Subnet이 아니다.**
> 이름만 public일 뿐, 4단계에서 **IGW로 가는 라우트가 연결되어야** 진짜 Public Subnet이 된다.

---

## 3. Internet Gateway 생성 + VPC 연결

```bash
IGW_ID=$(aws ec2 create-internet-gateway \
  --tag-specifications 'ResourceType=internet-gateway,Tags=[{Key=Name,Value=codyssey-igw}]' \
  --query 'InternetGateway.InternetGatewayId' --output text)
aws ec2 attach-internet-gateway --internet-gateway-id $IGW_ID --vpc-id $VPC_ID
```

**무엇을 하나**
- VPC와 인터넷을 잇는 **출입구(정문)** 를 만들고 VPC에 붙인다.

**왜 두 단계인가**
- `create` : IGW라는 리소스만 생성 (어디에도 안 붙은 상태)
- `attach` : 특정 VPC에 연결. **VPC 1개에는 IGW 1개만** 붙일 수 있다

> 정리할 때는 반대로 **detach → delete** 순서가 필요하다.

---

## 4. Route Table 생성 + 경로 추가 + 서브넷 연결

```bash
RT_ID=$(aws ec2 create-route-table --vpc-id $VPC_ID \
  --tag-specifications 'ResourceType=route-table,Tags=[{Key=Name,Value=codyssey-public-rt}]' \
  --query 'RouteTable.RouteTableId' --output text)
aws ec2 create-route --route-table-id $RT_ID --destination-cidr-block 0.0.0.0/0 --gateway-id $IGW_ID
aws ec2 associate-route-table --route-table-id $RT_ID --subnet-id $SUBNET_ID
```

**무엇을 하나**
- "목적지별로 어디로 보낼지" 정하는 **이정표(라우팅 규칙표)** 를 만든다.

**3개 명령의 역할**

| 명령 | 역할 |
|---|---|
| `create-route-table` | VPC 안에 빈 라우팅 테이블 생성 (기본으로 `10.0.0.0/16 → local` 경로만 존재) |
| `create-route` | `0.0.0.0/0 → IGW` 경로 추가 = "VPC 내부가 아닌 모든 목적지는 IGW로 보내라" |
| `associate-route-table` | 이 테이블을 2단계 서브넷에 적용 |

**결과 라우팅 테이블**

| Destination | Target | 의미 |
|---|---|---|
| `10.0.0.0/16` | local | VPC 내부 통신은 내부에서 처리 |
| `0.0.0.0/0` | igw-xxxx | 그 외(인터넷) 전부 IGW로 |

> 📌 **Public Subnet의 정의**: 연결된 라우트 테이블에 `0.0.0.0/0 → IGW` 경로가 있는 서브넷.
> 이 경로가 없으면 Private Subnet이다.

**확인**
```bash
aws ec2 describe-route-tables --route-table-ids $RT_ID
```

---

## 5. Security Group 생성 + 인바운드 규칙

```bash
SG_ID=$(aws ec2 create-security-group --group-name codyssey-web-sg \
  --description "HTTP from anywhere, SSH from my IP" --vpc-id $VPC_ID \
  --query 'GroupId' --output text)
aws ec2 authorize-security-group-ingress --group-id $SG_ID --protocol tcp --port 80 --cidr 0.0.0.0/0
aws ec2 authorize-security-group-ingress --group-id $SG_ID --protocol tcp --port 22 --cidr ${MY_IP}/32
```

**무엇을 하나**
- 인스턴스 앞에 붙는 **방화벽(현관 도어락)**. 어떤 포트로, 누가 들어올 수 있는지 정한다.

**규칙 설명**

| 포트 | 소스 | 이유 |
|---|---|---|
| 80 (HTTP) | `0.0.0.0/0` | 웹 서비스는 누구나 접속 가능해야 함 |
| 22 (SSH) | `내IP/32` | 서버 관리 접속은 **나만** (`/32` = IP 딱 1개) |

**특징**
- 기본값은 **인바운드 전부 차단, 아웃바운드 전부 허용**
- **Stateful**: 들어온 요청에 대한 응답은 규칙이 없어도 자동으로 나간다
- `0.0.0.0/0`에 전체 포트(0-65535)를 여는 규칙은 만들지 않는다 → 최소 권한 원칙

> `${MY_IP}/32` 처럼 중괄호를 쓰는 이유: 변수 이름 바로 뒤에 `/32`가 붙어 있어서 변수의 끝을 명확히 하기 위함

---

## 6. 키 페어 생성

```bash
aws ec2 create-key-pair --key-name codyssey-key --query 'KeyMaterial' --output text > ~/.ssh/codyssey-key.pem
chmod 400 ~/.ssh/codyssey-key.pem
```

**무엇을 하나**
- SSH 접속용 **공개키/개인키 쌍**을 만든다.
  - 공개키 → AWS가 보관, 인스턴스에 자동 설치
  - 개인키 → `KeyMaterial`로 **딱 한 번만** 내려받을 수 있음 → `.pem` 파일로 저장

**옵션 설명**
- `> ~/.ssh/codyssey-key.pem` : 출력 결과를 파일로 저장
- `chmod 400` : 소유자만 읽기 가능하게 권한 제한
  - 권한이 너무 열려 있으면 SSH가 `UNPROTECTED PRIVATE KEY FILE!` 오류를 내며 접속을 거부한다

> ⚠️ `.pem` 파일은 **절대 GitHub에 올리지 않는다.** 분실하면 재발급 불가 → 새 키 페어로 인스턴스를 다시 만들어야 한다.

---

## 7. AMI(서버 이미지) 찾기

```bash
AMI_ID=$(aws ec2 describe-images --owners amazon \
  --filters "Name=name,Values=al2023-ami-2023*-x86_64" "Name=state,Values=available" \
  --query 'sort_by(Images,&CreationDate)[-1].ImageId' --output text)
```

**무엇을 하나**
- EC2를 만들 때 쓸 **OS 이미지(AMI)** 의 ID를 찾는다. AMI ID는 리전마다 다르고 수시로 갱신되므로 직접 검색한다.

**옵션 설명**
- `--owners amazon` : AWS 공식 이미지만 (아무나 올린 이미지 제외)
- `Name=name,Values=al2023-ami-2023*-x86_64` : Amazon Linux 2023, x86 아키텍처
- `Name=state,Values=available` : 사용 가능한 것만
- `sort_by(Images,&CreationDate)[-1]` : 생성일 순 정렬 후 **마지막(= 최신)** 1개

---

## 8. EC2 인스턴스 생성 → 대기 → 퍼블릭 IP 확인

```bash
INSTANCE_ID=$(aws ec2 run-instances --image-id $AMI_ID --instance-type t3.micro \
  --key-name codyssey-key --subnet-id $SUBNET_ID --security-group-ids $SG_ID \
  --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=codyssey-web}]' \
  --query 'Instances[0].InstanceId' --output text)
aws ec2 wait instance-running --instance-ids $INSTANCE_ID
PUBLIC_IP=$(aws ec2 describe-instances --instance-ids $INSTANCE_ID \
  --query 'Reservations[0].Instances[0].PublicIpAddress' --output text)
```

**지금까지 만든 것이 여기서 전부 합쳐진다**

| 옵션 | 값 | 의미 |
|---|---|---|
| `--image-id` | 7단계 AMI | 어떤 OS로? |
| `--instance-type t3.micro` | 2 vCPU / 1GB | 어떤 사양으로? (프리 티어 대상) |
| `--key-name` | 6단계 키 | 어떤 키로 SSH 접속? |
| `--subnet-id` | 2단계 서브넷 | 어느 네트워크 구역에? |
| `--security-group-ids` | 5단계 SG | 어떤 방화벽을 붙여서? |

**나머지 명령**
- `aws ec2 wait instance-running` : 인스턴스가 `running` 상태가 될 때까지 **자동으로 기다림** (보통 수십 초)
- `describe-instances ... PublicIpAddress` : 2단계 설정 덕분에 자동 할당된 **퍼블릭 IP** 조회

> 💰 **과금 시작 지점**: 인스턴스 실행 시간, EBS(디스크), 퍼블릭 IPv4 주소에 비용이 발생한다.

---

## 9. 리소스 ID 저장

```bash
echo "VPC=$VPC_ID SUBNET=$SUBNET_ID IGW=$IGW_ID RT=$RT_ID SG=$SG_ID EC2=$INSTANCE_ID IP=$PUBLIC_IP" | tee ~/codyssey-ids.txt
```

- `tee` : 화면에 출력하면서 **동시에 파일로 저장**
- 용도: 터미널을 닫아도 ID를 잃지 않게 → **리소스 정리(cleanup)** 때 사용

> ⚠️ 이 파일도 GitHub 저장소 폴더 밖(홈 디렉터리)에 둔다.

---

## 전체 흐름 요약

```
[1] VPC (10.0.0.0/16)                    ← 나만의 네트워크
 ├─ [3] Internet Gateway (attach)        ← 인터넷 출입구
 ├─ [4] Route Table (0.0.0.0/0 → IGW)    ← "밖으로 가는 건 IGW로"
 │     └─ associate → Subnet
 └─ [2] Public Subnet (10.0.1.0/24, 퍼블릭 IP 자동 할당)
        └─ [8] EC2 (AMI[7] + Key[6])
               └─ [5] Security Group (80: 전체 / 22: 내 IP)
```

**외부 요청이 웹 서버까지 가는 경로**

```
브라우저 → 퍼블릭 IP → IGW → Route Table → Subnet → Security Group(80 허용?) → EC2 Nginx
```

하나라도 빠지면 접속 실패:
- IGW 미연결 / 라우트 없음 → 인터넷과 단절 (타임아웃)
- 퍼블릭 IP 없음 → 외부에서 찾아올 주소 없음
- SG에 80 규칙 없음 → 방화벽 차단 (타임아웃)
- Nginx 미실행 → 연결 거부 (Connection refused)

---

## 생성 순서 vs 삭제 순서

리소스끼리 의존 관계가 있어서 **만든 순서의 역순**으로 지워야 한다.

| 생성 순서 | 삭제 순서 |
|---|---|
| 1. VPC | 1. EC2 종료 (EBS 함께 삭제 확인) |
| 2. Subnet | 2. 키 페어 삭제 |
| 3. IGW 생성 → attach | 3. Security Group 삭제 |
| 4. Route Table → route → associate | 4. Route Table 연결 해제 → 삭제 |
| 5. Security Group | 5. IGW detach → delete |
| 6. Key Pair | 6. Subnet 삭제 |
| 7~8. EC2 | 7. VPC 삭제 |

> 예: EC2가 남아 있으면 Subnet/SG 삭제 불가, IGW가 붙어 있으면 VPC 삭제 불가.

---

## 실행 시 주의사항 / 자주 나는 오류

| 증상 | 원인 | 해결 |
|---|---|---|
| `zsh: command not found: #` | Mac zsh는 기본적으로 대화형 셸에서 `#` 주석을 인식하지 않음 | `setopt interactivecomments` 실행 후 붙여넣기, 또는 주석 줄 빼고 실행 |
| `UnauthorizedOperation ... service control policy` | 조직 SCP가 해당 리전 차단 | 프로젝트 리전(`ap-southeast-2`)에서 실행 |
| `UnauthorizedOperation ... not authorized to perform: ec2:XXX` | IAM 정책에 해당 Action 없음 | 정책에 필요한 Action만 추가 |
| `Invalid id: ""` / `MissingParameter` | 앞 단계 실패로 변수가 비어 있음 | `echo $VPC_ID` 등으로 값 확인 후 앞 단계부터 재실행 |
| SSH 타임아웃 | 내 공인 IP가 바뀜 / SG 22 규칙 누락 | 0단계 재실행 후 SG에 새 IP 추가 |
| `UNPROTECTED PRIVATE KEY FILE!` | `.pem` 권한이 너무 넓음 | `chmod 400 ~/.ssh/codyssey-key.pem` |

**실행 팁**
- 한 번에 전부 붙여넣지 말고 **단계별로** 실행 → 각 단계 후 `echo $변수명` 으로 값 확인
- 각 단계 후 콘솔(시드니 리전)에서 리소스가 보이는지 확인 + 스크린샷
- 콘솔 → CloudTrail → 이벤트 기록에서 `CreateVpc` 등을 열면 **사용자 이름: codyssey-lab** 확인 가능 (최소권한 사용자로 작업했다는 증빙)
