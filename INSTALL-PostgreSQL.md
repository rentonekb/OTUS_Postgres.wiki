# Добрый день.
1. Развернул в Hyper-V Ubuntu 22.04.3 LTS 
2. Поставил [Docker engine](https://docs.docker.com/engine/install/ubuntu/ ) 
3. На хосте ubuntu создал каталог mkdir /var/postgreSQL
4. docker run -p 5432:5432 -v /var/lib/postgresql/data:/var/lib/postgresql/data --name PG_OTUS -e POSTGRES_PASSWORD=123 -d postgres
5. docker exec -it PG_OTUS bash
6. Зашел в psql - 
root@e1ffc24b3d28:/# psql -U postgres
psql (17.0 (Debian 17.0-1.pgdg120+1))
Type "help" for help.

postgres=#

