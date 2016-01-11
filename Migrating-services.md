# Migration of services

## Image service

### Deployment of image service

`ansible-playbook --private-key ~/.ssh/NBN -vvvv -u ubuntu -s -i dev/ansible-inventories/als/images.als.scot dev/ala-install/ansible/image-service.yml
`

### Migration of the database

Backup: `sudo pg_dump -U images images -W -h localhost -f /data/images.sql`

Import: `psql -U images -d images -f /data/images.sql`

### Migration of images

`sudo tar zcvf /data/images.tgz /data/images/elasticsearch /data/images/store`