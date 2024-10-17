Задание по установке PostgreSQL в doker и монтирование каталога data в хост машину.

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
7. Создал таблицу  otus_pg_install
8. Наполнил данными 
postgres=# INSERT INTO OTUS_PG_INSTALL (brand_name)
VALUES
('Toyota'),
('Ford'),
('Chevrolet'),
('BMW'),
('Mercedes-Benz'),
('Audi'),
('Honda'),
('Hyundai'),
('Volkswagen'),
('Nissan'),
('Kia'),
('Lexus'),
('Subaru'),
('Mazda'),
('Volvo'),
('Porsche'),
('Jaguar'),
('Land Rover'),
('Ferrari'),
('Lamborghini');
9. Удалил контейнер - **docker rm -f PG_OTUS**
10. Развернул новый контейнер и примонтировал туда же /var/lib/postgresql/data
11. Получил ранее созданную таблицу 
postgres=# **\du**
                         List of roles
 Role name |                         Attributes
-----------+------------------------------------------------------------
 postgres  | Superuser, Create role, Create DB, Replication, Bypass RLS

postgres=# \dt
              List of relations
 Schema |      Name       | Type  |  Owner
--------+-----------------+-------+----------
 public |** otus_pg_install** | table | postgres
(1 row)


12. Проверил наполнение таблицы данными 
postgres=# select * from otus_pg_install;
 id |  brand_name
----+---------------
  1 | Toyota
  2 | Ford
  3 | Chevrolet
  4 | BMW
  5 | Mercedes-Benz
  6 | Audi
  7 | Honda
  8 | Hyundai
  9 | Volkswagen
 10 | Nissan
 11 | Kia
 12 | Lexus
 13 | Subaru
 14 | Mazda
 15 | Volvo
 16 | Porsche
 17 | Jaguar
 18 | Land Rover
 19 | Ferrari
 20 | Lamborghini
(20 rows)

postgres=#
