# Развёртывание etcd

etcd разворачивается на узлах:

- cs1: 192.168.1.33
- cs2: 192.168.1.34
- cs3: 192.168.1.35

Каждый узел одновременно является частью etcd-кластера и узлом PostgreSQL + Patroni.

## 1. Установка etcd

На каждом узле:

sudo apt update  
sudo apt install -y etcd etcd-client

## 2. Каталог данных

sudo mkdir -p /var/lib/etcd  
sudo chown etcd:etcd /var/lib/etcd

## 3. Конфигурация etcd

### cs1 — 192.168.1.33

sudo tee /etc/default/etcd > /dev/null <<'EOF'  
`ETCD_NAME="cs1"
ETCD_DATA_DIR="/var/lib/etcd"
ETCD_LISTEN_PEER_URLS="http://192.168.1.33:2380"
ETCD_LISTEN_CLIENT_URLS="http://192.168.1.33:2379,http://127.0.0.1:2379"
ETCD_INITIAL_ADVERTISE_PEER_URLS="http://192.168.1.33:2380"
ETCD_ADVERTISE_CLIENT_URLS="http://192.168.1.33:2379"
ETCD_INITIAL_CLUSTER="cs1=http://192.168.1.33:2380,cs2=http://192.168.1.34:2380,cs3=http://192.168.1.35:2380"
ETCD_INITIAL_CLUSTER_TOKEN="postgres-ha-etcd"
ETCD_INITIAL_CLUSTER_STATE="new"
EOF`

### cs2 — 192.168.1.34

sudo tee /etc/default/etcd > /dev/null <<'EOF'  
`ETCD_NAME="cs2"
ETCD_DATA_DIR="/var/lib/etcd"
ETCD_LISTEN_PEER_URLS="http://192.168.1.34:2380"
ETCD_LISTEN_CLIENT_URLS="http://192.168.1.34:2379,http://127.0.0.1:2379"
ETCD_INITIAL_ADVERTISE_PEER_URLS="http://192.168.1.34:2380"
ETCD_ADVERTISE_CLIENT_URLS="http://192.168.1.34:2379"
ETCD_INITIAL_CLUSTER="cs1=http://192.168.1.33:2380,cs2=http://192.168.1.34:2380,cs3=http://192.168.1.35:2380"
ETCD_INITIAL_CLUSTER_TOKEN="postgres-ha-etcd"
ETCD_INITIAL_CLUSTER_STATE="new"
EOF`

### cs3 — 192.168.1.35

sudo tee /etc/default/etcd > /dev/null <<'EOF'  
`ETCD_NAME="cs3"
ETCD_DATA_DIR="/var/lib/etcd"
ETCD_LISTEN_PEER_URLS="http://192.168.1.35:2380"
ETCD_LISTEN_CLIENT_URLS="http://192.168.1.35:2379,http://127.0.0.1:2379"
ETCD_INITIAL_ADVERTISE_PEER_URLS="http://192.168.1.35:2380"
ETCD_ADVERTISE_CLIENT_URLS="http://192.168.1.35:2379"
ETCD_INITIAL_CLUSTER="cs1=http://192.168.1.33:2380,cs2=http://192.168.1.34:2380,cs3=http://192.168.1.35:2380"
ETCD_INITIAL_CLUSTER_TOKEN="postgres-ha-etcd"
ETCD_INITIAL_CLUSTER_STATE="new"
EOF`

## 4. Запуск etcd

sudo systemctl restart etcd  
sudo systemctl enable etcd  
sudo systemctl status etcd --no-pager

## 5. Проверка

На любом узле:

etcdctl endpoint health --cluster
etcdctl member list

Ожидаемый результат:

- все три endpoint healthy;
- в member list присутствуют cs1, cs2, cs3.
