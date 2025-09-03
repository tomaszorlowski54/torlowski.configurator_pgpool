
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

# step 2 init cluster and start replication
```
ansible-playbook /etc/ansible/roles/torlowski.configurator_pgpool/site.yml -u root --tags "init_cluster"  -e "env=test" -vv --limit test-fg-db-1
```



#### verification of pgpool and watchdog status
```
psql -h 192.168.1.48 -p 9999 -U pgpool postgres -c "show pool_nodes"
pcp_watchdog_info -h 192.168.1.48 -p 9898 -U pgpool
```


#### recovery node 2 and node 3 (need to be sure that failed node has postgres switched off)
```
pcp_recovery_node -h 192.168.1.48 -p 9898 -U pgpool -n 1
pcp_recovery_node -h 192.168.1.48 -p 9898 -U pgpool -n 2
```

