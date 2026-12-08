# Подготовка ОС

Выполняется на всех узлах: `cs1`, `cs2`, `cs3`, `lb1`, `lb2`.

## 1. Имена узлов

cs1:  
`sudo hostnamectl set-hostname cs1`

cs2:  
`sudo hostnamectl set-hostname cs2`

cs3:  
`sudo hostnamectl set-hostname cs3`

lb1:  
`sudo hostnamectl set-hostname lb1`

lb2:  
`sudo hostnamectl set-hostname lb2`

## 2. /etc/hosts

Добавьте на всех узлах:

192.168.1.33 cs1  
192.168.1.34 cs2  
192.168.1.35 cs3  

192.168.1.40 lb1  
192.168.1.41 lb2  

192.168.1.100 pg-vip

## 3. Синхронизация времени

sudo apt install -y chrony  
sudo systemctl enable --now chrony  
chronyc sources

## 4. Базовые пакеты

sudo apt update  
sudo apt install -y curl wget gnupg lsb-release vim net-tools

## 5. Проверка

hostname  
ping -c 2 cs1  
ping -c 2 cs2  
ping -c 2 cs3
