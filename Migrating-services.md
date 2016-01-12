This wiki documents steps required to migrate a number of the NBN/ALS services.

## Image service

### Deployment of image service

```
ansible-playbook --private-key ~/.ssh/NBN -vvvv -u ubuntu -s -i dev/ansible-inventories/als/images.als.scot dev/ala-install/ansible/image-service.yml
```

### Migration of the image database & file system

To backup the source image database, use the command:
```
sudo pg_dump -U images images -W -h localhost -f /data/images.sql
```

To restore the database:
```
psql -W -U images -d images -h localhost -f images.sql
```

### Migration of images

Image files and derivatives are stored on the filesystem. To migrate these data:

```
sudo tar zcvf images.tgz /data/images/elasticsearch /data/images/store
```

This tar should be copied to the new machine and extracted.

```
sudo tar zxvf images.tgz -C /
```

Change ownership

```
sudo chown -R tomcat7:tomcat7 /data/images
```
