Welcome to the scripts wiki!

# JQ
### Script returns uncode list of secrets without helm release information
`kubectl get secret -n erir-prod  -o json | jq '[.items[] | { "name": .metadata.name, "data": .data | map_values(@base64d)} | select (.name | startswith("sh.helm.release") | not)]'`

# PSQL 
### Script to get info about number of connections to Postgre DB.
`select usename, count(*) from pg_stat_activity group by usename;

select count(*) from pg_stat_activity;

show max_connections`

### Create backup of exact database(metabase)
`
pg_dump -h 127.0.0.1 -p 5432 -U stolon -d metabase > rkn_metabase_bu_uat.sql
`

# Ansible

### Do ping to all hosts
`
ansible all  -i ./hosts -m ping --extra-vars 'ansible_user=user ansible_password=password'
`