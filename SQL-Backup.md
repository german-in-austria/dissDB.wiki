### Backup
```
sudo docker exec $(sudo docker ps -q --filter name=r-diss-db-diss-db-postgres-1-1) pg_dump -U diss-db-user dissdb > dissdb-2020-01-29.sql 2>dissdb-2020-01-29_sql.err
```
