# Предварительные требования

## Топология стенда

| Роль | Узел | IP-адрес |
|---|---|---|
| etcd | etcd1 | 192.168.1.33 |
| etcd | etcd2 | 192.168.1.34 |
| etcd | etcd3 | 192.168.1.35 |
| PostgreSQL + Patroni | pg1 | 192.168.1.33 |
| PostgreSQL + Patroni | pg2 | 192.168.1.34 |
| PostgreSQL + Patroni | pg3 | 192.168.1.35 |
| HAProxy + Keepalived | lb1 | 192.168.1.40 |
| HAProxy + Keepalived | lb2 | 192.168.1.41 |
| VIP | pg-vip | 192.168.1.100 |
| Мониторинг | mon1 | 192.168.1.50 |

## Требования

- Astra Linux 1.8.3
- PostgreSQL 15
- Patroni
- etcd
- HAProxy
- Keepalived
- Prometheus
- Grafana
- Node Exporter
- PostgreSQL Exporter

## Сетевые порты

| Порт | Назначение |
|---|---|
| 22 | SSH |
| 2379 | etcd client |
| 2380 | etcd peer |
| 5432 | PostgreSQL |
| 8008 | Patroni REST API |
| 9100 | Node Exporter |
| 9187 | PostgreSQL Exporter |
| 5000 | PostgreSQL primary через HAProxy |
| 5001 | PostgreSQL replicas через HAProxy |
| 7000 | Patroni API через HAProxy |
| 3000 | Grafana |
| 9090 | Prometheus |
