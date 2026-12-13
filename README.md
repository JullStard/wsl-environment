# Развёртывание окружения в WSL (Ubuntu 24.04)

**Студент:** Стародумова Юлия Николаевна

**Пользователь Linux:** `starodumova-yu-n`

**ОС:** Windows + WSL 2, Ubuntu 24.04

**Установлено:** Python 3 (интерпретатор), gcc (компилятор), PostgreSQL 16

---

## 1. Установка WSL и Ubuntu

В PowerShell от имени администратора выполнена команда:

```
wsl --install -d Ubuntu-24.04
```

![Установка WSL](img/01-wsl-install.png)

## 2. Создание пользователя Linux

После перезагрузки компьютера Ubuntu запустилась автоматически. Создан пользователь `starodumova-yu-n` и задан пароль.

![Создание пользователя](img/02-user.png)

## 3. Проверка пользователя и версии ОС

Выполнены команды `whoami`, `date`, `lsb_release -a`.

![Проверка пользователя](img/03-ubuntu-user-check.png)

## 4. Обновление системы

```
sudo apt update && sudo apt upgrade -y
```

Начало обновления:

![Начало обновления](img/04-update-start.png)

Завершение обновления:

![Завершение обновления](img/05-update-finish.png)

## 5. Установка SDK и компилятора

Установлены Python 3, pip, venv и компилятор gcc (пакет `build-essential`):

```
sudo apt install -y python3 python3-pip python3-venv build-essential
```

![Установка SDK и компилятора](img/06-sdk-install.png)

Тестовая проверка работы:

![Тестовая проверка](img/07-sdk-test.png)

## 6. Установка PostgreSQL

```
sudo apt install postgresql postgresql-contrib
sudo service postgresql start
```

![Установка PostgreSQL](img/08-postgres-install.png)

## 7. Создание пользователя и базы данных

В консоли `psql` созданы пользователь и база данных `study_db`.

![Создание базы](img/09-postgres-create-db.png)

## 8. Работа с базой данных

Выполнено подключение под созданным пользователем и проверена работа с БД.

![Работа с БД](img/10-postgres-work.png)

## Итог

В WSL развёрнуто окружение: Ubuntu 24.04, Python 3, компилятор gcc и СУБД PostgreSQL 16. Все шаги подтверждены скриншотами с датой и временем.
