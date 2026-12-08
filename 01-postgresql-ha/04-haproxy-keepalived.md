# HAProxy + Keepalived

Выполняется на узлах:

- lb1: 192.168.1.40
- lb2: 192.168.1.41

## 1. Установка пакетов

sudo apt update  
sudo apt install -y haproxy keepalived

## 2. Конфигурация HAProxy

sudo tee /etc/haproxy/haproxy.cfg > /dev/null <<'EOF'  

    global
        log /dev/log local0
        maxconn 2000
        daemon

    defaults
        log global
        mode tcp
        timeout connect 5s
        timeout client 30s
        timeout server 30s

    listen postgres_primary
        bind *:5000
        mode tcp
        option tcplog
        balance roundrobin

        default-server inter 3s fall 3 rise 2

        server cs1 192.168.1.33:5432 check port 8008 check inter 3s
        server cs2 192.168.1.34:5432 check port 8008 check inter 3s
        server cs3 192.168.1.35:5432 check port 8008 check inter 3s

    listen postgres_replicas
        bind *:5001
        mode tcp
        option tcplog
        balance roundrobin

        default-server inter 3s fall 3 rise 2

        server cs1 192.168.1.33:5432 check port 8008 check inter 3s
        server cs2 192.168.1.34:5432 check port 8008 check inter 3s
        server cs3 192.168.1.35:5432 check port 8008 check inter 3s

    listen patroni_api
        bind *:7000
        mode http
        option httplog

        server cs1 192.168.1.33:8008 check inter 3s
        server cs2 192.168.1.34:8008 check inter 3s
        server cs3 192.168.1.35:8008 check inter 3s
    EOF`

## 3. Проверка конфигурации HAProxy

haproxy -c -f /etc/haproxy/haproxy.cfg

## 4. Запуск HAProxy

sudo systemctl restart haproxy  
sudo systemctl enable haproxy  
sudo systemctl status haproxy --no-pager

## 5. Конфигурация Keepalived

### lb1 — 192.168.1.40

sudo tee /etc/keepalived/keepalived.conf > /dev/null <<'EOF'

    global_defs {
        router_id lb1
    }

    vrrp_script chk_haproxy {
        script "/usr/bin/killall -0 haproxy"
        interval 2
        weight 2
        fall 2
        rise 2
    }

    vrrp_instance VI_1 {
        state MASTER
        interface ens18
        virtual_router_id 51
        priority 150
        advert_int 1

        virtual_ipaddress {
            192.168.1.100/24
        }

        track_script {
            chk_haproxy
        }
    }
    EOF

### lb2 — 192.168.1.41

sudo tee /etc/keepalived/keepalived.conf > /dev/null <<'EOF'
 
    global_defs {
        router_id lb2
    }

    vrrp_script chk_haproxy {
        script "/usr/bin/killall -0 haproxy"
        interval 2
        weight 2
        fall 2
        rise 2
    }

    vrrp_instance VI_1 {
        state BACKUP
        interface ens18
        virtual_router_id 51
        priority 100
        advert_int 1

        virtual_ipaddress {
            192.168.1.100/24
        }

        track_script {
            chk_haproxy
        }
    }
    EOF

## 6. Запуск Keepalived

sudo systemctl restart keepalived  
sudo systemctl enable keepalived  
sudo systemctl status keepalived --no-pager

## 7. Проверка VIP

На lb1:

`ip addr show ens18 | grep 192.168.1.100`

Подключение через VIP:

`psql -h 192.168.1.100 -p 5000 -U postgres -d postgres -c "select pg_is_in_recovery();"`

Ожидаемый результат:

`f`

Подключение к репликам:

`psql -h 192.168.1.100 -p 5001 -U postgres -d postgres -c "select pg_is_in_recovery();"`

Ожидаемый результат:

`t`
