# Проверка кластера

## 1. Статус Patroni

`patronictl -c /etc/patroni/patroni.yml list`

## 2. Здоровье etcd

`etcdctl endpoint health --cluster`
`etcdctl member list`

## 3. Проверка VIP

`ip addr show ens18 | grep 192.168.1.100`

## 4. Подключение к primary

`psql -h 192.168.1.100 -p 5000 -U postgres -d postgres -c "select pg_is_in_recovery();"`

Ожидается:

`f`

## 5. Подключение к replica

`psql -h 192.168.1.100 -p 5001 -U postgres -d postgres -c "select pg_is_in_recovery();"`

Ожидается:

`t`

## 6. Проверка Patroni API

`curl http://192.168.1.33:8008`  
`curl http://192.168.1.34:8008`  
`curl http://192.168.1.35:8008`

## 7. Проверка метрик

`curl http://192.168.1.33:9100/metrics | head`  
`curl http://192.168.1.33:9187/metrics | head`  
`curl http://192.168.1.33:8008/metrics | head`  
`curl http://192.168.1.33:2379/metrics | head`

## 8. Проверка failover

1. Определите текущий leader:

`patronictl -c /etc/patroni/patroni.yml list`

2. Остановите Patroni на leader:

`sudo systemctl stop patroni`

3. Через 20–30 секунд проверьте список:

`patronictl -c /etc/patroni/patroni.yml list`

4. Убедитесь, что один из оставшихся узлов стал Leader.

5. Запустите Patroni обратно:

`sudo systemctl start patroni`

6. Убедитесь, что бывший leader присоединился как Replica.
