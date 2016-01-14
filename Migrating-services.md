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

## Occurrence database backend


### Deployment of backend database and processing

This is installed using the biocache-backend.yml playbook. Note: the /etc/hosts file on the target machine will need an entry for its new DNS name prior to running this script like so:

```
127.0.0.1      occurrence-db.als.scot    
```
To install backend run the following:

```
ansible-playbook --private-key ~/.ssh/NBN -vvvv -u ubuntu -s -i dev/ansible-inventories/als/occurrence-db.als.scot dev/ala-install/ansible/biocache-backend.yml
```

### Data migration

#### Occurrence DB

* Create a snapshot of the cassandra database, copy to new server.
```
sudo nodetool snapshot occ -t occ-migration-20160113
sudo tar zcvf /data/occ-migration-20160113.tgz /data/cassandra/data/occ/*/snapshots/occ-migration-20160113

```

* Extract the copy on the new machine.
```
sudo tar zxvf occ-migration-20160113.tgz -C /
```

To use this snapshot on the new machine follow these instructions:

* Shut down the cassandra:

```
service cassandra stop
```

* Clear all files in the commitlog directory:

```
rm /data/cassandra/commitlog/*
```

* Move the snapshot data

```
mv /data/cassandra/data/occ/attr/snapshots/occ-migration-20160113  /data/cassandra/data/occ/attr/  
mv /data/cassandra/data/occ/dellog/snapshots/occ-migration-20160113 /data/cassandra/data/occ/dellog/
mv /data/cassandra/data/occ/distribution_outliers/snapshots/occ-migration-20160113 /data/cassandra/data/occ/distribution_outliers/
mv /data/cassandra/data/occ/duplicates/snapshots/occ-migration-20160113 /data/cassandra/data/occ/duplicates/
mv /data/cassandra/data/occ/loc/snapshots/occ-migration-20160113 /data/cassandra/data/occ/loc/ 
mv /data/cassandra/data/occ/occ/snapshots/occ-migration-20160113 /data/cassandra/data/occ/occ/  
mv /data/cassandra/data/occ/occ_duplicates/snapshots/occ-migration-20160113 /data/cassandra/data/occ/occ_duplicates/
mv /data/cassandra/data/occ/occ_outliers/snapshots/occ-migration-20160113 /data/cassandra/data/occ/occ_outliers/ 
mv /data/cassandra/data/occ/outliers/snapshots/occ-migration-20160113 /data/cassandra/data/occ/outliers/  
mv /data/cassandra/data/occ/qa/snapshots/occ-migration-20160113 /data/cassandra/data/occ/qa/    
mv /data/cassandra/data/occ/qid/snapshots/occ-migration-20160113 /data/cassandra/data/occ/qid/   
mv /data/cassandra/data/occ/queryassert/snapshots/occ-migration-20160113 /data/cassandra/data/occ/queryassert/  
mv /data/cassandra/data/occ/taxon/snapshots/occ-migration-20160113 /data/cassandra/data/occ/taxon/   
mv /data/cassandra/data/occ/upload/snapshots/occ-migration-20160113 /data/cassandra/data/occ/upload/  

```

* Restart cassandra

```
service cassandra restart
```

* Run nodetool repair.

```
sudo nodetool repair occ attr  dellog  distribution_outliers  duplicates  loc  occ  occ_duplicates  occ_outliers  outliers  qa  qid  queryassert  taxon  upload
```


## Migrate Jenkins

On the old machine:

```
sudo service stop jenkins
sudo tar zcvf /data/backup/jenkins.tgz /var/lib/jenkins/*
sudo service start jenkins
```

Copy this to the new machine and extract

```
sudo service stop jenkins
rm /var/lib/jenkins/*
sudo tar zxvf jenkins.tgz -C /
sudo chown -R jenkins:jenkins /var/lib/jenkins/
sudo service start jenkins
```

