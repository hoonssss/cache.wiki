1.docker pull mysql:8 

2.docker images -> pull mysql:8 check
REPOSITORY                   TAG       IMAGE ID       CREATED        SIZE
mysql                        8         12af1be3715e   8 days ago     638MB

3.docker run -e MYSQL_ROOT_PASSWORD=[passworrd 특수문자X] -d -p 3306[port확인]:3306 mysql:8

4.docker ps
CONTAINER ID   IMAGE       COMMAND                   CREATED          STATUS          PORTS                               NAMES
3fc07d45b002   mysql:8     "docker-entrypoint.s…"   50 seconds ago   Up 50 seconds   33060/tcp, 0.0.0.0:3307->3306/tcp   competent_lovelace

5.docker exec -it 3fc07d45b002 mysql -p

Local

이리저리 설치 후 설정 맨 밑에서 MySQL -> Start MySQL server 클릭

cd /usr/local/mysql/bin 

./mysql -u root -p
- 비밀번호 입력 -> 접속완료 / root 계정 접속임

-데이터베이스 생성
CREATE DATABASE academy;

-데이터베이스 확인
show databases;

-데이터베이스 이동
use academy;

​