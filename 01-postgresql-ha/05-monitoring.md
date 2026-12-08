# Мониторинг: Prometheus, Grafana, Node Exporter, PostgreSQL Exporter

## Узлы мониторинга

- Prometheus и Grafana: mon1 — 192.168.1.50
- Node Exporter: все узлы
- PostgreSQL Exporter: cs1, cs2, cs3
- Patroni metrics: cs1, cs2, cs3
- etcd metrics: cs1, cs2, cs3

## 1. Node Exporter

На cs1, cs2, cs3, lb1, lb2:

sudo apt install -y prometheus-node-exporter  
sudo systemctl enable --now prometheus-node-exporter

Проверка:

`curl http://localhost:9100/metrics | head`

## 2. PostgreSQL Exporter

На cs1, cs2, cs3:

sudo apt install -y prometheus-postgres-exporter

Создайте пользователя мониторинга в PostgreSQL:

psql -h 127.0.0.1 -p 5432 -U postgres -d postgres <<'SQL'  
`CREATE USER exporter WITH PASSWORD 'CHANGE_ME_EXPORTER_PASSWORD';
GRANT pg_monitor TO exporter;
SQL`

Настройте переменную окружения:

sudo tee /etc/default/prometheus-postgres-exporter > /dev/null <<'EOF'
`DATA_SOURCE_NAME="postgresql://exporter:CHANGE_ME_EXPORTER_PASSWORD@127.0.0.1:5432/postgres?sslmode=disable"
EOF`

sudo systemctl restart prometheus-postgres-exporter  
sudo systemctl enable prometheus-postgres-exporter

Проверка:

`curl http://localhost:9187/metrics | head`

## 3. Prometheus

На mon1 — 192.168.1.50:

sudo apt install -y prometheus

sudo tee /etc/prometheus/prometheus.yml > /dev/null <<'EOF'  

    global:
      scrape_interval: 15s
      evaluation_interval: 15s

    scrape_configs:
      - job_name: "node_exporter"
        static_configs:
          - targets:
              - "192.168.1.33:9100"
              - "192.168.1.34:9100"
              - "192.168.1.35:9100"
              - "192.168.1.40:9100"
              - "192.168.1.41:9100"

      - job_name: "postgres_exporter"
        static_configs:
          - targets:
              - "192.168.1.33:9187"
              - "192.168.1.34:9187"
              - "192.168.1.35:9187"

      - job_name: "patroni"
        static_configs:
          - targets:
              - "192.168.1.33:8008"
              - "192.168.1.34:8008"
              - "192.168.1.35:8008"

      - job_name: "etcd"
        static_configs:
          - targets:
              - "192.168.1.33:2379"
              - "192.168.1.34:2379"
              - "192.168.1.35:2379"
    EOF

sudo systemctl restart prometheus  
sudo systemctl enable prometheus

Проверка:

`curl http://localhost:9090/-/healthy`  
`curl http://localhost:9090/api/v1/targets | grep -E "192.168.1.33|192.168.1.34|192.168.1.35"`

## 4. Grafana

На mon1 — `192.168.1.50`:

sudo apt install -y grafana

sudo systemctl enable --now grafana-server

Grafana будет доступна:

`http://192.168.1.50:3000`

Добавьте источник данных Prometheus:

`http://192.168.1.50:9090`

## 5. Рекомендуемые дашборды

- PostgreSQL Overview
- PostgreSQL Database
- Node Exporter Full
- Patroni Overview
- etcd Overview
