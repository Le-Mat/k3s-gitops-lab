симптом: шум в логах k3s каждые 30 сек, metrics-server 0/1
ключевая строка лога: no route to host на 10.0.2.15:10250
почему это указывает на firewalld (REJECT с icmp-host-prohibited)
проверка: добавление сети pod'ов в trusted → 1/1
решение: постоянное правило через Ansible