### Backup
```
sudo docker exec $(sudo docker ps -q --filter name=r-diss-db-diss-db-postgres-1-1) pg_dump -U diss-db-user dissdb > dissdb-2020-01-29.sql 2>dissdb-2020-01-29_sql.err
```
## In Testumgebung laden
### Alte Tabellen löschen
```
sudo docker exec $(sudo docker ps -q --filter name=r-diss-db-test-diss-db-postgres-1-test-1) psql -U diss-db-user dissdb -c "DROP SCHEMA public CASCADE;"
```
### Daten laden
```
sudo docker exec $(sudo docker ps -q --filter name=r-diss-db-test-diss-db-postgres-1-test-1) psql -U diss-db-user dissdb < dissdb-2020-01-29.sql
```