# AWS CLI로 실습 리소스 정리하기 (Cleanup)

> 실습 환경: IAM 사용자 `codyssey-lab` / 리전 `ap-southeast-2` (시드니)
> 정리 대상: EC2, EBS, Key Pair, Security Group, Route Table, Internet Gateway, Subnet, VPC
> ⚠️ **정리 전에 모든 증빙 캡처를 끝낸다.** 삭제한 리소스는 다시 캡처할 수 없다.

---

## 왜 순서가 중요한가

리소스끼리 **의존 관계**가 있어서 만든 순서의 **역순**으로 지워야 한다.
안쪽(사용 중인 것)을 먼저 지우지 않으면 바깥쪽 삭제가 `DependencyViolation` 오류로 실패한다.

```
생성:  VPC → Subnet → IGW → Route Table → SG → Key Pair → EC2
삭제:  EC2(+EBS) → Key Pair → SG → Route Table → IGW → Subnet → VPC
```

| 예시 | 이유 |
|---|---|
| EC2가 남아 있으면 SG·Subnet 삭제 불가 | 인스턴스의 네트워크 인터페이스(ENI)가 SG·Subnet을 사용 중 |
| 서브넷에 연결된 Route Table은 삭제 불가 | 연결(association)을 먼저 해제해야 함 |
| IGW가 붙어 있으면 VPC 삭제 불가 | detach → delete 순서 필요 |

---

## 0. 준비: 변수 다시 불러오기

터미널을 새로 열었다면 변수가 비어 있다. 구축할 때 저장해 둔 파일에서 다시 불러온다.

```bash
setopt interactivecomments            # zsh에서 # 주석을 쓰기 위해 (한 번만)

cat ~/codyssey-ids.txt                # 저장된 ID 확인
export $(cat ~/codyssey-ids.txt)      # VPC, SUBNET, IGW, RT, SG, EC2, IP 변수로 등록

echo $VPC $SUBNET $IGW $RT $SG $EC2   # 값이 다 나오는지 확인
aws sts get-caller-identity           # user/codyssey-lab 인지 확인
aws configure get region              # ap-southeast-2 인지 확인
```

> 💡 `codyssey-ids.txt`는 `VPC=... SUBNET=...` 형식이라 `export $(cat ...)`로 한 번에 변수가 된다.
> 구축할 때와 변수 이름이 다르다 (`$VPC_ID` → `$VPC`, `$INSTANCE_ID` → `$EC2` 등).

**EBS 볼륨 ID도 미리 확인** (인스턴스를 지우면 조회할 수 없다)
```bash
VOL_ID=$(aws ec2 describe-instances --instance-ids $EC2 \
  --query 'Reservations[0].Instances[0].BlockDeviceMappings[0].Ebs.VolumeId' --output text)
echo $VOL_ID

# 인스턴스 종료 시 볼륨도 같이 삭제되는 설정인지 확인 → true 여야 함
aws ec2 describe-instances --instance-ids $EC2 \
  --query 'Reservations[0].Instances[0].BlockDeviceMappings[0].Ebs.DeleteOnTermination'
```

📸 **캡처**: 정리 전 상태 — EC2 → **볼륨** 목록 (8GiB 볼륨 1개, in-use)

---

## 1. EC2 인스턴스 종료 (Terminate)

```bash
aws ec2 terminate-instances --instance-ids $EC2
aws ec2 wait instance-terminated --instance-ids $EC2      # 완전히 종료될 때까지 대기 (1~2분)

aws ec2 describe-instances --instance-ids $EC2 \
  --query 'Reservations[0].Instances[0].State.Name' --output text   # terminated
```

- **Stop(중지) ≠ Terminate(종료)**: 중지는 EBS 요금이 계속 나간다. 정리는 반드시 **종료**.
- 종료하면 **퍼블릭 IP도 자동 반납**된다 (퍼블릭 IPv4 요금 중단).
- 종료된 인스턴스는 콘솔 목록에 **약 1시간 정도 `종료됨` 상태로 남아 있다가** 사라진다. 정상이다.

📸 **캡처**: 터미널 `terminated` 출력 + EC2 콘솔 인스턴스 상태 `종료됨`

---

## 2. EBS 볼륨 삭제 확인

`DeleteOnTermination: true`였다면 인스턴스와 함께 자동 삭제된다.

```bash
aws ec2 describe-volumes --volume-ids $VOL_ID
# → InvalidVolume.NotFound 오류가 나오면 삭제 완료

# 계정 전체에 남은 볼륨이 있는지 확인 (미사용 볼륨 포함) → [] 이면 OK
aws ec2 describe-volumes --query 'Volumes[].[VolumeId,State,Size]' --output table
```

**만약 볼륨이 `available` 상태로 남아 있다면** (미사용 볼륨 = 요금 발생)
```bash
aws ec2 delete-volume --volume-id $VOL_ID
```

📸 **캡처**: 터미널 결과 + EC2 콘솔 → **볼륨** 목록이 비어 있는 화면

---

## 3. 키 페어 삭제

```bash
aws ec2 delete-key-pair --key-name codyssey-key
aws ec2 describe-key-pairs --query 'KeyPairs[].KeyName'    # codyssey-key 없으면 OK

rm -f ~/.ssh/codyssey-key.pem                              # 로컬 개인키도 삭제 (선택)
```

- 키 페어 자체는 과금되지 않지만, 쓰지 않는 자격 증명은 남겨두지 않는 것이 보안 원칙이다.

---

## 4. Elastic IP 확인

이번 실습에서는 Elastic IP를 **할당하지 않았다**. 남은 것이 없는지만 확인한다.

```bash
aws ec2 describe-addresses        # "Addresses": [] 이면 OK
```

**만약 남아 있다면**
```bash
aws ec2 release-address --allocation-id <eipalloc-xxxx>
```

> 💰 Elastic IP는 **인스턴스에 연결되지 않은 채 할당만 되어 있어도 과금**된다.

📸 **캡처**: `"Addresses": []` 출력 또는 VPC 콘솔 → **탄력적 IP** 빈 목록

---

## 5. Security Group 삭제

```bash
aws ec2 delete-security-group --group-id $SG
```

- `DependencyViolation` 오류가 나면 → 인스턴스의 네트워크 인터페이스가 아직 정리 중인 것. **1~2분 기다렸다가 다시 실행**.
- VPC의 `default` 보안 그룹은 직접 지울 수 없고, 7단계에서 VPC와 함께 자동 삭제된다.

---

## 6. Route Table 연결 해제 → 삭제

```bash
# 서브넷과의 연결(association) ID 조회
ASSOC_ID=$(aws ec2 describe-route-tables --route-table-ids $RT \
  --query 'RouteTables[0].Associations[0].RouteTableAssociationId' --output text)
echo $ASSOC_ID                                             # rtbassoc-xxxx

aws ec2 disassociate-route-table --association-id $ASSOC_ID   # 연결 해제
aws ec2 delete-route-table --route-table-id $RT               # 삭제
```

- `0.0.0.0/0 → IGW` 경로는 라우팅 테이블을 삭제하면 함께 사라지므로 따로 지울 필요 없다.
- VPC의 **기본(main) 라우팅 테이블**은 7단계에서 VPC와 함께 자동 삭제된다.

---

## 7. Internet Gateway 분리 → 삭제

```bash
aws ec2 detach-internet-gateway --internet-gateway-id $IGW --vpc-id $VPC
aws ec2 delete-internet-gateway --internet-gateway-id $IGW
```

📸 **캡처**: VPC 콘솔 → **인터넷 게이트웨이** 목록에서 `codyssey-igw`가 사라진 화면

---

## 8. Subnet 삭제

```bash
aws ec2 delete-subnet --subnet-id $SUBNET
```

---

## 9. VPC 삭제

```bash
aws ec2 delete-vpc --vpc-id $VPC
```

- VPC를 지우면 그 안의 **기본 라우팅 테이블, default 보안 그룹, 기본 네트워크 ACL**도 함께 삭제된다.

📸 **캡처**: VPC 콘솔 → **VPC** 목록에서 `codyssey-vpc`가 사라진 화면
(이름 없는 기본 VPC 1개는 AWS가 만든 것이라 그대로 둔다)

---

## 10. 최종 확인 (한 번에)

```bash
echo "== EC2 ==";      aws ec2 describe-instances --filters "Name=tag:Name,Values=codyssey-web" \
                         --query 'Reservations[].Instances[].State.Name' --output text
echo "== EBS ==";      aws ec2 describe-volumes --query 'Volumes[].VolumeId' --output text
echo "== EIP ==";      aws ec2 describe-addresses --query 'Addresses[].PublicIp' --output text
echo "== NAT ==";      aws ec2 describe-nat-gateways --filter "Name=state,Values=available" \
                         --query 'NatGateways[].NatGatewayId' --output text
echo "== IGW ==";      aws ec2 describe-internet-gateways --filters "Name=tag:Name,Values=codyssey-igw" \
                         --query 'InternetGateways[].InternetGatewayId' --output text
echo "== VPC ==";      aws ec2 describe-vpcs --filters "Name=tag:Name,Values=codyssey-vpc" \
                         --query 'Vpcs[].VpcId' --output text
```

**기대 결과**
| 항목 | 기대값 |
|---|---|
| EC2 | `terminated` (또는 빈 값) |
| EBS / EIP / NAT / IGW / VPC | 빈 값 |

📸 **캡처**: 이 출력 전체 (cleanup-checklist의 핵심 증빙)

---

## 11. 마무리 (콘솔에서)

- **IAM 액세스 키 비활성화 → 삭제**: IAM → 사용자 → `codyssey-lab` → 보안 자격 증명 → 액세스 키 → 비활성화 → 삭제
  - CLI 정리가 **전부 끝난 뒤** 마지막에 한다 (키를 먼저 지우면 CLI를 못 쓴다)
  - 쓰지 않는 장기 자격 증명은 유출 위험이 있으므로 삭제가 원칙
- **비용 확인**: 콘솔 홈 → **Cost and usage** (크레딧 잔액, 이번 달 비용)
- **로컬 파일 정리 (선택)**: `rm ~/codyssey-ids.txt`

📸 **캡처 (선택)**: Cost and usage 화면

---

## 자주 나는 오류

| 오류 | 원인 | 해결 |
|---|---|---|
| `DependencyViolation` | 아직 다른 리소스가 사용 중 | 순서 확인 / 인스턴스 종료 후 1~2분 대기 후 재시도 |
| `InvalidParameterValue ... ""` / `MissingParameter` | 변수가 비어 있음 | 0단계 `export $(cat ~/codyssey-ids.txt)` 다시 실행 |
| `InvalidVolume.NotFound` | 볼륨이 이미 삭제됨 | 정상 (삭제 완료 증거) |
| `InvalidRouteTableID.NotFound` 등 `NotFound` | 이미 삭제된 리소스 | 정상, 다음 단계로 |
| `UnauthorizedOperation` | 정책에 해당 Delete/Detach 권한 없음 or 리전 불일치 | `aws configure get region` 확인 / 정책에 Action 추가 |
| `Unknown options: ...` | zsh에서 `#` 주석을 인자로 인식 | `setopt interactivecomments` 실행 |

---

## docs/cleanup-checklist.md 에 옮길 체크리스트

```markdown
# 리소스 정리 체크리스트

| # | 항목 | 정리 방법 | 결과 | 근거 |
|---|---|---|---|---|
| 1 | EC2 인스턴스 | terminate-instances | ☐ Terminated | 스크린샷 |
| 2 | EBS 볼륨 (미사용 포함) | 인스턴스 종료 시 자동 삭제 (DeleteOnTermination=true) | ☐ 삭제 확인 | describe-volumes 빈 값 |
| 3 | Elastic IP | 할당하지 않음 | ☐ 없음 확인 | describe-addresses 빈 값 |
| 4 | Key Pair | delete-key-pair | ☐ 삭제 | |
| 5 | Security Group | delete-security-group | ☐ 삭제 | |
| 6 | Route Table | disassociate → delete | ☐ 삭제 | |
| 7 | Internet Gateway | detach → delete | ☐ 삭제 | 스크린샷 |
| 8 | Subnet | delete-subnet | ☐ 삭제 | |
| 9 | VPC | delete-vpc | ☐ 삭제 | 스크린샷 |
| 10 | NAT Gateway | 생성하지 않음 | ☐ 해당 없음 | describe-nat-gateways 빈 값 |
| 11 | ELB/ALB, RDS | 생성하지 않음 | ☐ 해당 없음 | |
| 12 | IAM 액세스 키 | 비활성화 → 삭제 | ☐ 삭제 | |
| 13 | 비용 확인 | Cost and usage 화면 | ☐ 확인 | 스크린샷 |

**정리 순서와 이유**: EC2(+EBS) → Key Pair → SG → Route Table → IGW → Subnet → VPC
리소스 간 의존 관계 때문에 생성의 역순으로 삭제했다. (예: EC2의 ENI가 SG·Subnet을 사용 중이면 삭제 불가, IGW가 연결된 VPC는 삭제 불가)

**과금 요인 정리**: EC2 실행 시간, EBS 볼륨(인스턴스 중지 상태여도 과금), 퍼블릭 IPv4 주소, 미연결 Elastic IP.
VPC·Subnet·IGW·Route Table·SG 자체는 무료지만 과제 요구사항에 따라 모두 삭제했다.
```
