# postgresql-ha-cluster

![](./ha-cluster-image.jpg)

Потоки:

Клиенты --> VIP --> HAProxy (проверка health-чеков Patroni :8008)

:5432 --> только MASTER узел (запись)

:5433 --> только REPLICA узлы (чтение)

Patroni <> etcd: регистрация, heartbeat, выборы (кворум 2/3)

PostgreSQL --> PostgreSQL: потоковая репликация WAL

keepalived LB1  LB2: VRRP-сообщения, передача VIP при отказе

[Предварительные требования](./01-postgresql-ha/00-prerequisites.md)

[Подготовка операционной системы](./01-postgresql-ha/01-os-preparation.md)

[Развертывание etcd](./01-postgresql-ha/02-etcd.md)

[Установка PostgreSQL + Patroni](./01-postgresql-ha/03-postgresql-patroni.md)

[Развертывание HAProxy](./01-postgresql-ha/04-haproxy-keepalived.md)

[Мониторинг узлов системы](./01-postgresql-ha/05-monitoring.md)

[Проверка кластера](./01-postgresql-ha/06-verification.md)

