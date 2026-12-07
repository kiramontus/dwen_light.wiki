# Типовые задачи

## 1. Создайте схему и объекты
Для работы всех описанных примеров используется временная схема и набор объектов базы данных, которые необходимо создать до работы с любым примером.

Выполните скрипт 
``` sql
DROP SCHEMA dwen_sandbox CASCADE;

CREATE SCHEMA dwen_sandbox;
GRANT USAGE ON SCHEMA dwen_sandbox TO dwen;

CREATE TABLE dwen_sandbox.test_tab
(
    id          INTEGER GENERATED ALWAYS AS IDENTITY NOT NULL,
    txt_1       DATE txt_2         TEXT NULL,
    int         INTEGER NULL,
    ts          TIMESTAMP NULL,
    inserted_at TIMESTAMP NULL,
    updtated_at TIMESTAMP NULL
);

GRANT ALL PRIVILEGES ON TABLE dwen_sandbox.test_tab TO dwen;
```

## Зависимости между задачами
Если необходимо выполнять несколько задач в строгой последовательности - можно создавать задачи с зависимостью.

Например нужно выполнить 3 задачи последовательно:
* Первая задача вставляет строку в dwen_sandbox.test_tab
* Вторая задача - задержка 60 секунд
* Третья задач обновляет вставленную строку из первой задачи
``` sql
DO
$$
DECLARE
    v_tid int;
BEGIN
    v_tid := dwen.new_task(p_task_status := 'READY',
                           p_execute_string := 'INSERT INTO dwen_sandbox.test_tab (txt, inserted_at) VALUES (''Hello world 001'', CURRENT_TIMESTAMP);',
                           p_timeout_minutes := 5);

    v_tid := dwen.new_task(p_task_status := 'WAIT_TASK',
                           p_execute_string := 'SELECT PG_SLEEP(60);',
                           p_timeout_minutes := 5,
                           p_ready_after_task := v_tid);

    v_tid := dwen.new_task(p_task_status := 'WAIT_TASK',
                           p_execute_string := 'UPDATE dwen_sandbox.test_tab SET txt_2 = ''UPDATED ROW'', updated_at = CURRENT_TIMESTAMP WHERE txt = ''Hello world 001'';',
                           p_timeout_minutes := 5,
                           p_ready_after_task := v_tid);
END;
$$ LANGUAGE plpgsql;
```
Посмотреть результат:
``` sql
SELECT * FROM  dwen_sandbox.test_tab ORDER BY inserted_at DESC;
```