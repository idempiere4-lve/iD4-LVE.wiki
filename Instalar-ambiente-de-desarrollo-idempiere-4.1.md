
sudo su postgres
psql -p 5433 -U postgres -c "CREATE ROLE adempiere SUPERUSER LOGIN PASSWORD 'adempiere'"
createdb  --template=template0 -E UNICODE -O adempiere -U adempiere idempiere
createdb  -p 5433 --template=template0 -E UNICODE -O adempiere -U adempiere idempiere
createdb  -p 5433 -h localhost --template=template0 -E UNICODE -O adempiere -U adempiere idempiere
psql -p 5433 -h localhost -d idempiere -U adempiere -c "ALTER ROLE adempiere SET search_path TO adempiere, pg_catalog"
psql -p 5433 -h localhost -d idempiere -U adempiere -c 'CREATE EXTENSION "uuid-ossp"'
psql -p 5433 -h localhost -d idempiere -U adempiere -f /home/jojeda/sources/Adempiere_pg.dmp

cd /home/jojeda/sources/iDempiere4/migration/
./migrate_postgresql.sh i4.1 commint | psql -h localhost -p 5433 -U adempiere -d idempiere >i4.1.log