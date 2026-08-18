# Мониторинг Zabbix и CyberPower UPS с помощью Ansible

[English](README.md) | [Русский](README_RU.md)

Ansible-проект для развёртывания Zabbix 6.0 LTS с MariaDB и Nginx на Ubuntu
22.04 и настройки Zabbix Agent для сбора показателей ИБП CyberPower через
утилиту PowerPanel `pwrstat`.

## Возможности

- воспроизводимое развёртывание сервера Zabbix;
- база MariaDB с кодировкой и сортировкой `utf8mb4_bin`;
- хранение паролей вне репозитория с поддержкой Ansible Vault;
- настройка веб-интерфейса через Nginx;
- минимальное правило sudo, разрешающее только `pwrstat -status`;
- сбор модели, прошивки, состояния, напряжения, заряда, времени работы, нагрузки и последнего события питания;
- только безопасные примеры узлов и IP-адреса из диапазона документации.

## Архитектура

```text
CyberPower UPS
      |
 PowerPanel/pwrstat
      |
 Zabbix Agent ------> Zabbix Server ------> MariaDB
                            |
                          Nginx
```

## Требования

- Ansible Core 2.15 или новее;
- коллекция `community.mysql`;
- Ubuntu 22.04 для сервера Zabbix;
- Debian/Ubuntu с установленным CyberPower PowerPanel для мониторинга ИБП;
- SSH-доступ и право выполнять sudo.

## Быстрый старт

```bash
ansible-galaxy collection install -r requirements.yml
cp inventories/production/hosts.example.yml inventories/production/hosts.yml
cp inventories/production/group_vars/all.example.yml inventories/production/group_vars/all.yml
ansible-vault encrypt inventories/production/group_vars/all.yml
ansible-playbook playbooks/site.yml --ask-vault-pass
```

Проверка элемента данных на узле с агентом:

```bash
zabbix_agentd -t ups.model
```

В веб-интерфейсе Zabbix создайте элементы данных с ключами `ups.input`,
`ups.battery`, `ups.load` и другими ключами из файла `cyberpower.conf`.
Готовый импортируемый шаблон Zabbix можно добавить следующим этапом.

## Безопасность

Не публикуйте реальные inventory-файлы, пароли, токены API, дампы баз данных и
сведения о внутренней сети. Значения в репозитории являются безопасными
заглушками. Перед публикацией веб-интерфейса в интернете ограничьте сетевой
доступ и настройте TLS.

## Источники

- [Официальная страница установки Zabbix 6.0](https://www.zabbix.com/download?zabbix=6.0&os_distribution=ubuntu&os_version=22.04&components=server_frontend_agent&db=mysql&ws=nginx)
- [Официальная документация по созданию базы](https://www.zabbix.com/documentation/current/en/manual/appendix/install/db_scripts)
- [Официальная документация UserParameter](https://www.zabbix.com/documentation/current/en/manual/config/items/userparameters)
