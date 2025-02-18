**가상머신**

- 독자적인 커널을 포함하는 완전한 운영체제를 가진다. → 호스트의 자원을 공유받는 별개의 컴퓨터? 기생 컴퓨터?
- 하이퍼바이저를 통해 자원을 할당받는다.
  - 1형 하이퍼바이저는 호스트 운영체제를 거치지 않고 직접 하드웨어 자원을 관리한다.
  - 2형 하이퍼바이저는 호스트 운영체제에 자원을 요청한다.

**컨테이너**

- 호스트 커널을 공유하는 부분적인 운영체제를 가진다.

## Docker containers on Linux VS Docker containers on non-Linux

Docker engine은 기본적으로 리눅스 시스템에서 작동한다.

호스트 머신이 리눅스 커널을 사용한다면 도커 컨테이너는 실제로 호스트 커널 위에서 돌아간다.

도커 엔진은 이미지와 컨테이너를 생성, 삭제, 실행하며, 각 컨테이너가 커널에 지나치게 많은 자원을 요청하지 않도록 중재자 역할을 한다.

윈도우, 맥 등 리눅스 커널을 사용하지 않는 운영체제에서는 날것의… 도커 엔진 대신 Docker Desktop을 사용한다.

Docker Desktop은 하이퍼바이저로 경량의 리눅스 가상머신을 구동하여 그 위에서 컨테이너를 실행한다. 리눅스 시스템을 필요로 하는 컨테이너가 비-리눅스 커널과 호환되지 않기 때문이다.

리눅스에서도 Docker Desktop을 이용할 수 있는데, 이 경우 호스트 커널을 사용할 수 있음에도 불구하고 가상머신을 사용하여 컨테이너를 실행한다. Docker Desktop 사용 경험을 일관되게 유지하기 위함이다.

가상머신 위에서 컨테이너를 실행한다는 것은, 각 컨테이너마다 커널을 가진다는 뜻이 아니다. 이런 경우 일반 가상머신과 컨테이너는 크게 다를 바가 없어진다. 각 컨테이너는 하나의 가상머신의 커널을 공유한다. 호스트 커널과 컨테이너 사이에 하나의 커널 레이어가 더 있는 것이다.

![image](https://github.com/user-attachments/assets/ffa25de2-e60b-4d45-b660-3438ea079fc1)

(사진 출처: AWS)

---
# Bibliography
- [하이퍼바이저란 무엇인가요? - AWS](https://aws.amazon.com/ko/what-is/hypervisor/#:~:text=%ED%95%98%EC%9D%B4%ED%8D%BC%EB%B0%94%EC%9D%B4%EC%A0%80%EB%8A%94%20%EB%8B%A8%EC%9D%BC%20%EB%AC%BC%EB%A6%AC%EC%A0%81,%EA%B0%80%EC%83%81%20%EB%A8%B8%EC%8B%A0%EC%97%90%20%ED%95%A0%EB%8B%B9%ED%95%A9%EB%8B%88%EB%8B%A4)
- [Why does Docker Desktop for Linux run a VM - Docker Docs](https://docs.docker.com/desktop/troubleshoot-and-support/faqs/linuxfaqs/#why-does-docker-desktop-for-linux-run-a-vm)
- [Install Docker Engine - Docker Docs](https://docs.docker.com/engine/install/)
- [Docker Desktop - Docker Docs](https://docs.docker.com/desktop/)
- [Virtual Machine Manager - Docker Docs](https://docs.docker.com/desktop/features/vmm/?utm_source=chatgpt.com)
