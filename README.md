# Лабораторная работа: Основы Ansible в DevOps

---

## Ход работы

## 1. Установка Ansible на управляющую машину (Linux/WSL)

### Шаг 1.1: Установили Python и Ansible, проверили версию

<img width="974" height="424" alt="image" src="https://github.com/user-attachments/assets/70bbfd7a-2dcf-4a14-add5-8172db98eaef" />


## 2. Подготовка SSH ключей для управляемых машин

SSH ключи используются для аутентификации Ansible на управляемых хостах без ввода пароля.

### Шаг 2.1: Генерация SSH ключевой пары на управляющей машине и установка прав доступа на приватный ключ
```bash
ssh-keygen -t rsa -b 4096 -f ~/.ssh/ansible_key -N ""
```
<img width="974" height="513" alt="image" src="https://github.com/user-attachments/assets/c579cdca-af21-433f-91f5-1afc908f1dc1" />


## 3. Запуск управляемого контейнера в Docker

### Шаг 3.1: Сборка, запуск контейнера и его проверка
```bash
# Перейдите в директорию с docker-compose.yml
cd /path/to/project

# Сборка образа
docker-compose build

# Запуск контейнера в фоновом режиме
docker-compose up -d
```
<img width="974" height="557" alt="image" src="https://github.com/user-attachments/assets/b9c1fad0-d253-4832-a5d4-1bad8063d6ba" />

## 4. Проверка SSH подключения к контейнеру

### Шаг 4.1: Проверка SSH подключения
```bash
ssh -i ~/.ssh/ansible_key -p 2222 ansible@localhost
```

Ожидаемый результат: вы должны попасть в bash контейнера без ввода пароля.

<img width="970" height="453" alt="image" src="https://github.com/user-attachments/assets/b4222219-2201-4240-8f60-d0c1846bdfe8" />


Выход из контейнера:
```bash
exit
```

---

## 5. Проверка инвентарного файла Ansible (inventory)

```bash
ansible-inventory -i inventory.ini --list
```
<img width="773" height="485" alt="image" src="https://github.com/user-attachments/assets/a76266f7-84e9-4c3e-8253-ea9636f86428" />

---

## 6. Проверка подключения Ansible к управляемому хосту

### Шаг 6.1: Тест ping
```bash
ansible -i inventory.ini managed_hosts -m ping
```
<img width="974" height="485" alt="image" src="https://github.com/user-attachments/assets/d812a5fe-5591-4ebb-bb46-abbb7acaeb2f" />

```

### Шаг 6.2: Сбор информации о системе (facts)
```bash
ansible -i inventory.ini managed1 -m setup
```
<img width="938" height="664" alt="image" src="https://github.com/user-attachments/assets/814b68bd-2717-4939-89d9-2182005d3a5a" />


Вывело всю информацию о системе управляемого хоста.

### Шаг 6.3: Выполнение простой команды
```bash
ansible -i inventory.ini managed1 -m command -a "uname -a"
```
<img width="1322" height="109" alt="image" src="https://github.com/user-attachments/assets/c0319a0b-a284-4c59-8b83-1146f797959b" />

Ожидаемый вывод:
```
managed1 | CHANGED | rc=0 >>
Linux f3a4c8b0c4a2 5.15.0-92-generic #102-Ubuntu SMP Thu Jan 9 10:54:01 UTC 2025 x86_64 GNU/Linux
```

---

## 7. Создание и запуск Ansible Playbook

### Шаг 7.1: Запуск playbook
```bash
# Запуск playbook
ansible-playbook -i inventory.ini playbook.yml
```

### Шаг 7.2: Вывод playbook

<img width="1320" height="646" alt="image" src="https://github.com/user-attachments/assets/f302d3c9-c86e-4fdb-870d-8a30cc348c74" />


```
PLAY [managed_hosts] ************************************************************

TASK [Gathering Facts] **********************************************************
ok: [managed1]

TASK [Update package list] ******************************************************
changed: [managed1]

TASK [Install required packages] ************************************************
changed: [managed1]

TASK [Create test directory] ****************************************************
changed: [managed1]

TASK [Create test file with content] ********************************************
changed: [managed1]

TASK [Display file content] *****************************************************
ok: [managed1] => {
    "msg": "File content from managed host: Hello from Ansible!\nThis is a test file created by Ansible playbook."
}

TASK [Get system information] ***************************************************
ok: [managed1] => {
    "msg": "System: Linux, Hostname: f3a4c8b0c4a2, Uptime: 12 min"
}

PLAY RECAP ************************************************************
managed1 : ok=7 changed=4 unreachable=0 failed=0 skipped=0 rescued=0 ignored=0
```

---

## 8. Задания для выполнения

### Задание 1: Базовое подключение
1. Установили Ansible на нашей машине
2. Сгенерировали SSH ключевую пару
3. Создали инвентарный файл `inventory.ini`
4. Проверили подключение командой `ansible-inventory --list`
5. Выполнили ping к управляемому хосту

---

### Задание 2: Базовые ad-hoc команды
1. Получите информацию о ядрах CPU управляемого хоста:
   ```bash
   ansible -i inventory.ini managed1 -m setup -a "filter=ansible_processor_cores"
   ```

2. Проверьте свободное место на диске:
   ```bash
   ansible -i inventory.ini managed1 -m command -a "df -h"
   ```

3. Получите список всех пользователей:
   ```bash
   ansible -i inventory.ini managed1 -m command -a "cat /etc/passwd"
   ```

4. Измените временную зону хоста на UTC:
   ```bash
   ansible -i inventory.ini managed1 -m command -a "timedatectl set-timezone UTC"
   ```
<img width="974" height="591" alt="image" src="https://github.com/user-attachments/assets/ed4a230f-14e4-4721-a733-9a5c6f9c9ba4" />


---

### Задание 3: Работа с файлами
1. Создали и запустиои новый playbook `task3_files.yml`:
    ```bash
   ansible-playbook -i inventory.ini task3_files.yml
   ```

<img width="974" height="453" alt="image" src="https://github.com/user-attachments/assets/45cfb958-a4ef-4c07-b987-0594750dbd49" />


---

## 10. Вывод

В ходе выполнения лабораторной работы установили Ansible на управляющую машину в системе linux, создали SSH ключи для управляемых машин,собрали и запустили управляемый контейнер в Docker, проверили SSH подключение к контейнеру, создали инвентарный файл Ansible (inventory), проверили подключение Ansible к управляемому хосту, создали и запустили Ansible Playbook, а также выполнили базовые ad-hoc команды.
---
