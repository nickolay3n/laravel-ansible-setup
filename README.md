# Laravel Docker Stack Deployment with Ansible

## Требования
- Ansible 2.9+
- Доступ по SSH к серверу
- Debian 11 (Bullseye)

## Быстрый старт

### 1. Клонировать репозиторий
```bash
git clone <repository-url>
cd <project-directory>
```
### Настроить inventory.ini
Отредактируйте файл inventory.ini и впишите IP вашего сервера:

ini
[laravel]
192.168.1.100


### Запустить плейбук
```bash
ansible-playbook -i inventory.ini laravel-playbook.yml
```

## Проверка работоспособности
После успешного выполнения плейбука:

Laravel приложение: http://<IP-сервера>/
phpMyAdmin: http://<IP-сервера>/pma/

Логин: db
Пароль: dbpass

## Структура проекта
```text
.
├── docker_role/              # Роль установки Docker
│   ├── tasks/main.yml
│   ├── vars/main.yml
│   └── handlers/main.yml
├── ansible-role-laravel/     # Роль развертывания Laravel
│   ├── tasks/
│   │   ├── main.yml
│   │   ├── setup-project.yml
│   │   └── start-containers.yml
│   ├── templates/
│   │   ├── docker-compose.yml.j2
│   │   ├── nginx.conf.j2
│   │   ├── php.Dockerfile.j2
│   │   └── .env.j2
│   ├── vars/
│   │   └── main.yml
│   └── handlers/
│       └── main.yml
├── inventory.ini             # Инвентарь с IP сервера
├── laravel-playbook.yml      # Главный плейбук
└── README.md                 # Эта документация
```

## Переменные
Основные переменные для настройки в ansible-role-laravel/vars/main.yml:

Переменная	Значение по умолчанию	Описание
project_root	/opt/laravel	Путь к проекту
mysql_user	db	Пользователь MySQL
mysql_password	dbpass	Пароль MySQL
nginx_version	1.24.0	Версия Nginx
php_version	8.4	Версия PHP
Идемпотентность
Плейбук идемпотентен - повторный запуск не вносит изменения, если система уже настроена.
