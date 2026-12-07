# Зависимости между задачами

Если необходимо выполнять несколько задач в строгой последовательности, можно создавать задачи с зависимостью.

Принцип действия механизма зависимости:
Для каждой задачи возможно установить зависимость от другой задачи.

В упрощенной версии расширения для задачи возможно указать зависимость только от одной задачи.

Зависимая задача создается в статусе WAIT_TASK и указывается ссылка на зависящую задачу.

<img alt="Описание картинки" src="../images/wait_task_.png" width="600"/>

В случае успешного выполнения зависимой задачи зависящая задача переводится из статуса **WAIT_TASK** в **READY** в момент обновления статуса зависимой задачи.

Если выполнение зависимой задачи было прервано вручную (статус **CANCELED**) или по тайм-ауту (**TIMEOUT**) или возникла ошибка во время выполнения (**ERROR**), то зависимая задача остается в статусе WAIT_TASK.

Для получения ID зависимой задачи добавляйте ее через функцию `dwen.new_task` или используйте последовательность dwen.s_task_id для более гибкого управления созданием задач через INSERT.

### Функция dwen.new_task
``` sql
CREATE FUNCTION dwen.new_task(
IN p_task_status VARCHAR(10),
IN p_execute_string TEXT,
IN p_timeout_minutes INTEGER DEFAULT 60,
IN p_ready_after_task INTEGER DEFAULT NULL)
RETURNS INTEGER AS
```
`p_task_status` Статус задачи

`p_execute_string` Выполняемая команда SQL или PL/pgSQL.

`p_timeout_minutes`
Тайм-аут в минутах. Не обязательное поле, если не указать, будет установлено значение по умолчанию — 60 минут. Если указать 0, механизм прерывания по тайм-ауту не будет вмешиваться в выполнение задачи.

`p_ready_after_task` Номер задачи, от которой зависит выполнение этой. Не обязательное поле.

### Пример добавления в очередь задач с зависимостями:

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