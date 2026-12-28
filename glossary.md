AWS(Amazon Web Services): 세계 최대 규모의 클라우드 기반 컴퓨팅 서비스를 제공하는 플랫폼.   
VPC(Vitual Private Cloud): 사용자만을 위한 격리된 가상 네트워크  
Subnet: VPC 를 쪼개어 더 작게 나눈 영역  
Route Table: 서브넷 혹은 IGW를 통해 네트워크를 목적지로 이동시키기 위한 이정표  
Internet Gateway: VPC 와 같은 사설 네트워크와 인터넷을 연결시켜주는 통로  
IAM: AWS 계정안에서 누가 어떤 리소스에 접근하고 바꿀수있는지 정하는 권한관리  
Security Group: 이 서버에 어떤 포트로 누가 들어올 수 있는지 정하는 방화벽  
EC2: 가상 서버  
SSH(Secure Shell): 원격지 컴퓨터에 네트워크를 통해 안전하게 접속해 명령어를 입력하고 제어할 수 있게 해주는 암호화 통신 프로토콜

SG와 IAM의 차이  
Security Group은 네트워크 트래픽을 막아요. "이 서버의 80 포트에 누가 접속할 수 있나?"를 정해요.
IAM은 AWS 조작 권한을 막아요. "이 사용자가 EC2를 만들거나 지울 수 있나?"를 정해요.
즉 SG는 서버로 들어오는 패킷을, IAM은 AWS 콘솔이나 API에서 하는 행동을 통제해요.


