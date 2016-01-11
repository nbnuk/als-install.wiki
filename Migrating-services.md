Migration

Deployment of image service
`
ansible-playbook --private-key ~/.ssh/NBN -vvvv -u ubuntu -s -i dev/ansible-inventories/als/images.als.scot dev/ala-install/ansible/image-service.yml
`