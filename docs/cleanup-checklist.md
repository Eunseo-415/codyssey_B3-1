# 리소스 정리 체크리스트

> 정리 일시: 2026-12-28 15:18 ~ 15:26 (KST)
> 정리 주체: IAM 사용자 `codyssey-lab` (AWS CLI) · 리전 `ap-southeast-2`
> 사용한 명령어: [`aws-cli-cleanup.md`](aws-cli-cleanup.md)

과금 방지를 위해 생성 시점부터 아래 리소스를 "정리 대상"으로 추적했다. (`~/codyssey-ids.txt`에 ID 저장 → 정리 시 `export $(cat ~/codyssey-ids.txt)`로 재사용)

| 리소스 | ID |
|---|---|
| EC2 | `i-048671ee6fac25ee6` (`codyssey-web`) |
| EBS (루트 볼륨) | `vol-08c4c8c7ccb077509` (8GiB, `DeleteOnTermination=true`) |
| Key Pair | `codyssey-key` (`key-0aff1526a83617a4b`) |
| Security Group | `sg-080864d3c2e394869` (`codyssey-web-sg`) |
| Route Table | `rtb-052c03bd5a5a1c76b` (`codyssey-public-rt`), 연결 `rtbassoc-0adca60e89e198773` |
| Internet Gateway | `igw-0ce1a39ce7c5d63cc` (`codyssey-igw`) |
| Subnet | `subnet-04ffa529bf6f00afc` (`codyssey-public-subnet`) |
| VPC | `vpc-0f1a4f350a882b482` (`codyssey-vpc`) |

---

## 체크리스트

| # | 항목 | 정리 방법 | 결과 | 근거 |
|---|---|---|---|---|
| 1 | EC2 인스턴스 | `terminate-instances` → `wait instance-terminated` | ☑ **terminated** | [1](#1-ec2-종료) |
| 2 | EBS 볼륨 (미사용 포함) | 인스턴스 종료 시 자동 삭제 (`DeleteOnTermination=true`) | ☑ 삭제 확인 (`InvalidVolume.NotFound`, 계정 볼륨 목록 빈 값) | [2](#2-ebs-볼륨--key-pair--elastic-ip) |
| 3 | Elastic IP | 할당하지 않음 | ☑ 없음 확인 (`"Addresses": []`) | [2](#2-ebs-볼륨--key-pair--elastic-ip) |
| 4 | Key Pair | `delete-key-pair` + 로컬 `.pem` 삭제 | ☑ 삭제 (`describe-key-pairs` → `[]`) | [2](#2-ebs-볼륨--key-pair--elastic-ip) |
| 5 | Security Group | `delete-security-group` | ☑ 삭제 (`"Return": true`) | [3](#3-sg--route-table--igw--subnet--vpc) |
| 6 | Route Table | `disassociate-route-table` → `delete-route-table` | ☑ 삭제 | [3](#3-sg--route-table--igw--subnet--vpc) |
| 7 | Internet Gateway | `detach-internet-gateway` → `delete-internet-gateway` | ☑ Detach 및 삭제 | [3](#3-sg--route-table--igw--subnet--vpc), [4](#4-콘솔-확인) |
| 8 | Subnet | `delete-subnet` | ☑ 삭제 | [3](#3-sg--route-table--igw--subnet--vpc), [4](#4-콘솔-확인) |
| 9 | VPC | `delete-vpc` (기본 라우팅 테이블·default SG·NACL 함께 삭제) | ☑ 삭제 | [3](#3-sg--route-table--igw--subnet--vpc), [5](#5-최종-확인) |
| 10 | NAT Gateway | 생성하지 않음 | ☑ 해당 없음 (빈 값) | [5](#5-최종-확인) |
| 11 | ELB/ALB, RDS | 생성하지 않음 (정책에 권한 자체가 없음) | ☑ 해당 없음 | |
| 12 | IAM 액세스 키 | 콘솔에서 비활성화 → 삭제 (CLI 정리 완료 후 마지막) | ☐ | |
| 13 | 비용 확인 | 콘솔 홈 Cost and usage | ☐ (선택) | |

> 삭제 명령(`delete-route-table`, `detach/delete-internet-gateway`, `delete-subnet`, `delete-vpc`)은 성공 시 출력이 없다. 오류 메시지가 없다는 것이 성공이며, 5번 최종 확인에서 남은 리소스가 없음을 재확인했다.

---

## 정리 순서와 이유

```
EC2(+EBS) → Key Pair → (EIP 확인) → Security Group → Route Table(연결 해제 → 삭제) → IGW(detach → delete) → Subnet → VPC
```

리소스 간 **의존 관계** 때문에 생성의 역순으로 삭제했다.
- EC2의 네트워크 인터페이스(ENI)가 SG·Subnet을 사용 중이면 SG·Subnet을 삭제할 수 없다 → EC2를 가장 먼저 종료.
- 서브넷에 연결된 라우팅 테이블은 연결(association)을 먼저 해제해야 삭제된다.
- IGW가 연결된 VPC는 삭제할 수 없어 detach → delete 순서가 필요하다.
- 인스턴스를 지우면 볼륨 ID를 조회할 수 없으므로, **종료 전에** 볼륨 ID와 `DeleteOnTermination` 값을 먼저 기록했다.

## 과금 요인

| 요인 | 이번 실습 | 정리 포인트 |
|---|---|---|
| EC2 실행 시간 | t3.micro 1대 | **중지(Stop)가 아닌 종료(Terminate)** |
| EBS 볼륨 | 루트 8GiB | 인스턴스를 중지해도 과금 → 종료 시 함께 삭제되는지 확인, 미사용 볼륨 잔존 여부 확인 |
| 퍼블릭 IPv4 | 자동 할당 1개 | 인스턴스 종료 시 자동 반납 (콘솔에서 퍼블릭 IP `-` 확인) |
| Elastic IP | 미사용 | 할당만 해두고 연결 안 해도 과금 → 목록이 비었는지 확인 |
| VPC·Subnet·IGW·Route Table·SG | 각 1개 | 자체는 무료지만 과제 요구사항에 따라 모두 삭제 |

---

## 증빙

### 0. 정리 전 준비 (변수 복원, 작업 주체·리전, 볼륨 ID 확인)
![prep](images/cleanup-00-prep-volume-id.png)

### 1. EC2 종료
`shutting-down` → `wait instance-terminated`
![terminate](images/cleanup-01-ec2-terminate-cli.png)

상태 `terminated`
![terminated](images/cleanup-01b-ec2-state-terminated.png)

콘솔: 인스턴스 상태 `종료됨`, 퍼블릭 IPv4 `-` (반납)
![console-terminated](images/cleanup-01c-ec2-console-terminated.png)

### 2. EBS 볼륨 · Key Pair · Elastic IP
- `describe-volumes --volume-ids vol-08c4c8c7ccb077509` → `InvalidVolume.NotFound` (자동 삭제됨)
- 계정 전체 볼륨 목록 → 빈 값
- `delete-key-pair` → `"Return": true`, `describe-key-pairs` → `[]`
- `describe-addresses` → `"Addresses": []`

![ebs-key-eip](images/cleanup-02-ebs-keypair-eip-cli.png)

콘솔: 종료된 인스턴스에 연결된 블록 디바이스 없음
![no-block-device](images/cleanup-02b-ec2-no-block-device.png)

### 3. SG · Route Table · IGW · Subnet · VPC
![network-cleanup](images/cleanup-03-sg-rt-igw-subnet-vpc-cli.png)

### 4. 콘솔 확인
인터넷 게이트웨이 `codyssey-igw` → No matching resource found
![igw-deleted](images/cleanup-04-igw-console-deleted.png)

서브넷 `codyssey-public-subnet` → No matching resource found
![subnet-deleted](images/cleanup-05-subnet-console-deleted.png)

### 5. 최종 확인
EC2 `terminated`, EBS·EIP·NAT·IGW·VPC 모두 빈 값
![final](images/cleanup-06-final-check.png)

### 6. (남은 작업) IAM 액세스 키 삭제 · 비용 확인
<!-- ![access-key-deleted](images/cleanup-07-access-key-deleted.png) -->
<!-- ![billing](images/cleanup-08-cost-and-usage.png) -->
