# PostgreSQL 15 + Patroni

Выполняется на узлах:

- cs1: 192.168.1.33
- cs2: 192.168.1.34
- cs3: 192.168.1.35

## 1. Установка PostgreSQL 15

sudo apt update  
sudo apt install -y postgresql-15 postgresql-client-15

## 2. Остановка стандартного кластера

sudo systemctl stop postgresql  
sudo systemctl disable postgresql

## 3. Установка Patroni

sudo apt install -y patroni

## 4. Каталоги

sudo mkdir -p /var/lib/postgresql/15/main  
sudo mkdir -p /etc/patroni  
sudo chown -R postgres:postgres /var/lib/postgresql/15/main

## 5. Конфигурация Patroni

### cs1 — 192.168.1.33

sudo tee /etc/patroni/patroni.yml > /dev/null <<'EOF'  

    scope: postgres-ha  
    namespace: /service/  
    name: cs1  

    restapi:  
      listen: 0.0.0.0:8008  
      connect_address: 192.168.1.33:8008  

    etcd3:  
    hosts:  
      - 192.168.1.33:2379  
      - 192.168.1.34:2379  
      - 192.168.1.35:2379  

    bootstrap:  
      dcs:  
        ttl: 30    
        loop_wait: 10  
        retry_timeout: 10  
        maximum_lag_on_failover: 1048576  
 
        postgresql:
          use_pg_rewind: true
          parameters:
          listen_addresses: "*"
          max_connections: 200
          shared_buffers: 1GB
          wal_level: replica
          max_wal_senders: 10
          max_replication_slots: 10
          hot_standby: "on"

    initdb:  
      - encoding: UTF8
      - data-checksums

    users:  
      admin:  
        password: "CHANGE_ME_ADMIN_PASSWORD"  
        options:  
          - createrole 
          - createdb 

    postgresql:  
      listen: 0.0.0.0:5432  
      connect_address: 192.168.1.33:5432  
      data_dir: /var/lib/postgresql/15/main  
      bin_dir: /usr/lib/postgresql/15/bin  
      config_dir: /etc/postgresql/15/main  

      authentication:  
        superuser:
          username: postgres
          password: "CHANGE_ME_POSTGRES_PASSWORD"

        replication:
          username: replicator
          password: "CHANGE_ME_REPLICATION_PASSWORD"

      parameters:
        unix_socket_directories: "/var/run/postgresql"

    tags:
      nofailover: false
      noloadbalance: false
      clonefrom: false
      nosync: false
    EOF

### cs2 — 192.168.1.34

Скопируйте конфигурацию cs1 и измените только:

    name: cs2  
    connect_address: 192.168.1.34:8008  
    connect_address: 192.168.1.34:5432  

### cs3 — 192.168.1.35

Скопируйте конфигурацию cs1 и измените только:  

    name: cs3  
    connect_address: 192.168.1.35:8008  
    connect_address: 192.168.1.35:5432  

## 6. Права на конфигурацию

sudo chown postgres:postgres /etc/patroni/patroni.yml  
sudo chmod 600 /etc/patroni/patroni.yml

## 7. Запуск Patroni

sudo systemctl enable patroni  
sudo systemctl restart patroni  
sudo systemctl status patroni --no-pager

## 8. Проверка кластера

patronictl -c /etc/patroni/patroni.yml list

Ожидаемый результат:

- один узел со статусом Leader;
- два узла со статусом Replica;
- все узлы в состоянии running.

## 9. Проверка PostgreSQL

    psql -h 127.0.0.1 -p 5432 -U postgres -d postgres -c "select pg_is_in_recovery();"

На primary должно быть:

    f

На replica должно быть:

    t
