1.docker ps
CONTAINER ID   IMAGE       COMMAND                   CREATED       STATUS       PORTS                               NAMES
22cbd97c55e6   redis:6.2   "docker-entrypoint.s…"   2 hours ago   Up 2 hours   0.0.0.0:6379->6379/tcp              sharp_solomon

2.docker exec -it 22cbd97c55e6 redis-cli
2.1 docker exec -it 22cbd97c55e6 redis-cli monitor -> Redis 환경 내 변화 감지
