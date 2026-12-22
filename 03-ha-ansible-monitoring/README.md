# Ansible Monitoring

![](./monitoring.jpg)


# Топология стенда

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
| Monitoring | mon1 | 192.168.3.50 |
| VIP | pg-vip | 192.168.1.100 |

## На всех шести управляемых серверах необходимо произвести установку пакетов:
apt install phython3 phython3-apt chrony
  

# Проверка

## Связность со всеми узлами
ansible pg_cluster -m ping
ansible lb_cluster -m ping
ansible monitoring -m ping

## Проверка без применения изменений
ansible-playbook site.yml --check --diff

## Развёртывание
ansible-playbook site.yml

## Статус Patroni
patronictl -c /etc/patroni/patroni.yml list

## VIP должен быть только на одном балансировщике
ip addr show dev eth0 | grep 192.168.1.100

## Подключение через VIP
psql "host=192.168.1.100 port=5000 user=postgres dbname=postgres"

## Важные нюансы
На lb1 и lb2 не устанавливайте PostgreSQL, Patroni или etcd: они предназначены только для HAProxy и Keepalived.

VIP должен быть свободен; Keepalived назначит его либо на lb1, либо на lb2.

При отказе lb1 VIP автоматически перейдёт на lb2; при восстановлении lb1 он снова станет MASTER из-за более высокого приоритета.

Каталог pg_data_dir перед первым запуском Patroni должен быть пустым, а стандартный postgresql@15-main запускать нельзя.
  
Проверка синтаксиса и dry-run

ansible-inventory --graph

ansible all -m ping

ansible-playbook site.yml --syntax-check

ansible-playbook site.yml --check --diff
Скорее всего выдаст ошибку, поэтому сразу приступайте к развертыванию

ansible-playbook site.yml
