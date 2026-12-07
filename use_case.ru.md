# Простой сценарий использования
Выбирайте, если Вам нужно запускать в асинхронном режиме SQL и PL/pgSQL задачи.
## 1. Установка / копирование файлов
См. базовая установка

## 2. Настройка
После того как файлы расширения размещены по нужным директориям, необходимо выполнить настройки в postgresql.conf.

```sql
-- Узнать расположение файла postgresql.conf запросом sql:
SHOW config_file;
```

Добавьте в postgresql.conf:

* в список загружаемых библиотек: **dwen_light**
```
shared_preload_libraries = 'dwen_light'
```
* в раздел CUSTOMIZED OPTIONS, в конец файла
```
dwen.max_execution_workers = 2
dwen.database = 'postgres'
dwen.role = 'dwen'
```
`max_execution_workers` - Количество процессов, которые будут запущены при старте сервера PostgreSQL для выполнения задач. Определяет количество задач, которые могут выполняться одновременно (параллельно). Если установить 1 - все задачи из очереди будут выполняться последовательно. Каждый запускаемый процесс требует около 20 Мб оперативной памяти.

`database` - база данных кластера, в которой будут выполняться задачи

`role` - роль, с полномочиями которой будут выполняться все действия с базой данных. Роль dwen будет создана автоматически во время установки расширения в PostgreSQL. Не меняйте этот параметр в простом сценарии использования.

## 3. Перезапуск PostgreSQL

Выполните перезапуск PostgreSQL
```
sudo systemctl restart postgresql
sudo systemctl status postgresql
```
_После перезапуска в log-файле PostgreSQL появятся ошибки - это нормально._

## 4. Установка расширения в PostgreSQL
Запустите psql:
```
sudo -i -u postgres
psql
```
Подключитесь к базе данных, в которой будет работать расширение. Должна совпадать с той, которая указана в параметре `dwen.database` из п. 2, и установите расширение:
```
\c postgres
CREATE EXTENSION dwen_light;
```
## 5. Повторно перезапустите PostgreSQL

В log-файле PostgreSQL должно появиться:
```
DWEn.ew>> DataWarehouse Engine initialization
DWEn.ew>> Engine worker started with PID 22225
DWEn.ew>> Connection to database [dwen.database]: postgres with role [dwen.role]: dwen
DWEn.ew>> Execution workers to run: 2
DWEn.ew>> DataWarehouse engine worker initialized
DWEn.01>> Execution worker [01] started with PID 22228
DWEn.00>> Execution worker [00] started with PID 22227
```
Или посмотрите в мониторе:
``` sql
SELECT * FROM dwen.dwen_status_monitor();
```
```
PID     WORKER                  STATUS                          TASK_STATUS                    TASK_ID  MINUTES_TO_TIMEOUT     
22225	DWEn engine     	ACTIVE			
22227	DWEn executor [00]	DWEN_WORKER_STATUS_ACTIVE	DWEN_WORKER_TASK_STATUS_WAIT	0	-1
22228	DWEn executor [01]	DWEN_WORKER_STATUS_ACTIVE	DWEN_WORKER_TASK_STATUS_WAIT	0	-1
```

Поздравляю, вы успешно установили расширение.
## 6. Hello word
Для демонстрации работы создайте первую задачу:
* Создайте схему и таблицу:
``` sql
CREATE SCHEMA dwen_sandbox;
GRANT USAGE ON SCHEMA dwen_sandbox TO dwen;

CREATE TABLE dwen_sandbox.test_tab
(
    id          INTEGER GENERATED ALWAYS AS IDENTITY NOT NULL,
    txt         TEXT                                 NULL,
    inserted_at TIMESTAMP
);
GRANT INSERT ON TABLE dwen_sandbox.test_tab TO dwen;
``` 

* Добавить задачу для асинхронного выполнения:
``` sql
INSERT INTO
    dwen.task
    (status, execute_string, timeout_minutes)
VALUES
    ('READY',
     'INSERT INTO dwen_sandbox.test_tab (txt, inserted_at) VALUES (''Hello world'', CURRENT_TIMESTAMP)',
     2);
```

В течение 10 секунд задача будет запущена.

* Проверьте результат
``` sql
SELECT * from dwen_sandbox.test_tab;
```