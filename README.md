
# standard role execution
```
# ansible-playbook /etc/ansible/roles/torlowski.configurator_pgpool/site.yml -u root -t "standard" -l rocky
```
# steps 0 clean install pgpool and postgres
```
ansible-playbook /etc/ansible/roles/torlowski.installator_postgres/site.yml -u root --tags "standard,start_postgres" --limit local_pgpool
ansible-playbook /etc/ansible/roles/torlowski.installator_pgpool/site.yml -u root -t "standard" -l local_pgpool
```
# step 1 configure pgpool
```
ansible-playbook /etc/ansible/roles/torlowski.configurator_pgpool/site.yml -u root --tags "configure_pgpool"  -e "env=test" --limit test-fg-db-1,test-fg-db-2,test-fg-db-3
```

# step 2 init cluster and start replication, need to be triggered only on one host, it is using delefate
```
ansible-playbook /etc/ansible/roles/torlowski.configurator_pgpool/site.yml -u root --tags "init_cluster"  -e "env=test" -vv --limit test-fg-db-1
```

# step 3 optional you can change and update FW entries on pgpoool nodes
```
ansible-playbook /etc/ansible/roles/torlowski.configurator_pgpool/site.yml -u root --tags "configure_firewalld"  -e "env=test" -v --limit test-fg-db-1,test-fg-db-2,test-fg-db-3
```

# prepare full fg from clean start 
``` 
# configure server, add freeipa access
ansible-playbook /etc/ansible/roles/torlowski.configurator_os/site.yml -u root --tags "standard,register_in_freeipa,extend_drives" -e "host_domain=\".stageapp.ngn.ber\" ipa_admin_user=torlowski-admin ipa_admin_pass=hMQbCK3pnSzv4xVZ7DPm"  --limit ngn_test_pgpool

# insstall postgres and pgpool
ansible-playbook /etc/ansible/roles/torlowski.installator_postgres/site.yml -u root --tags "standard,start_postgres" --limit ngn_test_pgpool
ansible-playbook /etc/ansible/roles/torlowski.installator_pgpool/site.yml -u root -t "standard" -l ngn_test_pgpool

# configure pgpool
ansible-playbook /etc/ansible/roles/torlowski.configurator_pgpool/site.yml -u root --tags "configure_pgpool"  -e "env=test" --limit test-fg-db-1,test-fg-db-2,test-fg-db-3

# init pgpool cluster
ansible-playbook /etc/ansible/roles/torlowski.configurator_pgpool/site.yml -u root --tags "init_cluster"  -e "env=test" -vv --limit test-fg-db-1

```


#### verification of pgpool and watchdog status
```
psql -h 10.64.11.53 -p 9999 -U pgpool postgres -c "show pool_nodes"
pcp_watchdog_info -h 10.64.11.53 -p 9898 -U pgpool
```
#### recovery node 2 and node 3 (need to be sure that failed node has postgres switched off)
```
pcp_recovery_node -h 10.64.11.53 -p 9898 -U pgpool -n 1
pcp_recovery_node -h 10.64.11.53 -p 9898 -U pgpool -n 2
```

# creatig fotogis database and acess:
```
psql -h <primary_host> -U postgres
CREATE USER fotogis WITH ENCRYPTED PASSWORD 'your_secure_password';
CREATE DATABASE fotogis OWNER fotogis;
\c fotogis

-- procedural language
CREATE EXTENSION IF NOT EXISTS plpgsql;

-- GIS extensions
CREATE EXTENSION IF NOT EXISTS postgis;
CREATE EXTENSION IF NOT EXISTS postgis_topology;

-- UUID generation
CREATE EXTENSION IF NOT EXISTS "uuid-ossp";

GRANT ALL PRIVILEGES ON DATABASE fotogis TO fotogis;


```