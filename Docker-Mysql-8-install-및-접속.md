1.docker pull mysql:8 

2.docker images -> pull mysql:8 check
REPOSITORY                   TAG       IMAGE ID       CREATED        SIZE
mysql                        8         12af1be3715e   8 days ago     638MB

3.docker run -e MYSQL_ROOT_PASSWORD=[passworrd 특수문자X] -d -p 3306[port확인]:3306 mysql:8

4.docker ps
CONTAINER ID   IMAGE       COMMAND                   CREATED          STATUS          PORTS                               NAMES
3fc07d45b002   mysql:8     "docker-entrypoint.s…"   50 seconds ago   Up 50 seconds   33060/tcp, 0.0.0.0:3307->3306/tcp   competent_lovelace

5.docker exec -it 3fc07d45b002 mysql -p