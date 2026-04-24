# Docker Compose - Servidores e Bancos de Dados

Projeto com um único `docker-compose.yaml` que cria 4 contêineres:

- `ubuntu-server` (Ubuntu 24.04)
- `centos-server` (CentOS 8)
- `postgres_db` (PostgreSQL 15)
- `redis_db` (Redis 7)

## Redes privadas

- `server1_net` (interno): `ubuntu-server` + `postgres_db`
- `server2_net` (interno): `centos-server` + `redis_db`

## Persistência

Volumes:

- `postgres_data`
- `redis_data`
- `ubuntu_data`
- `centos_data`

## Dependências

- `ubuntu-server` depende de `postgres_db`
- `centos-server` depende de `redis_db`

## Comandos executados

```bash
sudo docker-compose up -d
sudo docker ps --filter name='ubuntu_server' --filter name='centos_server' --filter name='postgres_db' --filter name='redis_db'
sudo docker network inspect practicas306_server1_net
sudo docker network inspect practicas306_server2_net
```

## Resultado da separação de rede

- `praticas306_server1_net`: apenas `ubuntu_server` e `postgres_db`
- `praticas306_server2_net`: apenas `centos_server` e `redis_db`
