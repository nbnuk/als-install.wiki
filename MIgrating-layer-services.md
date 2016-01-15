## Migration layer services

## Install layer services and geoserver

```
ansible-playbook --private-key ~/.ssh/NBN -vvvv -u ubuntu -s -i dev/ansible-inventories/als/occurrence-db.als.scot dev/ala-install/ansible/layer-service.yml
```

### Data migration


To backup the source image database, use the command:
```
sudo pg_dump -U layersdb layersdb -W -h localhost -f /data/layersdb.sql
```

To restore the database:
```
psql -W -U layersdb -d layersdb -h localhost -f layersdb.sql
```

Filesystem migration - includes geoserver configuration and shape/grid files.

```
tar zcvf geoserver_data.tgz /data/ala /var/lib/tomcat7/webapps/geoserver/data
```