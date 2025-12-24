Крок 1:
    - CREATE SCHEMA pandemic;
    - USE pandemic;
    - імпортую дані з infectious_cases.csv., загальна кількість імпортованих рядків -  10521

Крок 2
    - CREATE TABLE countries (
        id INT AUTO_INCREMENT PRIMARY KEY,
        entity varchar(150) NOT NULL,
        code varchar(10) NULL,
        UNIQUE KEY uq_entity_code (entity, code)
    ); - створюю таблицю для країн

    - INSERT INTO pandemic.countries (entity, code)
    SELECT DISTINCT Entity, Code
    FROM pandemic.infectious_cases; - заповнюю таблицю країн даними з infectious_cases
    
    - CREATE TABLE pandemic.infectious_cases_norm (
    id INT AUTO_INCREMENT PRIMARY KEY,
    entity_id INT NOT NULL,
    year SMALLINT NOT NULL,

    number_yaws INT NULL,
    polio_cases INT NULL,
    cases_guinea_worm INT NULL,

    number_rabies DOUBLE NULL,
    number_malaria DOUBLE NULL,
    number_hiv DOUBLE NULL,
    number_tuberculosis DOUBLE NULL,

    number_smallpox INT NULL,
    number_cholera_cases INT NULL,

    CONSTRAINT fk_cases_country
        FOREIGN KEY (entity_id)
        REFERENCES pandemic.countries(id)
        ON DELETE RESTRICT
        ON UPDATE CASCADE
    ); - створюю таблицю infectious_cases_norm яка буде нормована, поєдную її звязком з countries


    - INSERT INTO pandemic.infectious_cases_norm (
    entity_id, year,
    number_yaws, polio_cases, cases_guinea_worm,
    number_rabies, number_malaria, number_hiv, number_tuberculosis,
    number_smallpox, number_cholera_cases
    )
    SELECT
    c.id AS entity_id,
    ic.Year,

    CAST(NULLIF(TRIM(ic.Number_yaws), '') AS UNSIGNED)         AS number_yaws,
    CAST(NULLIF(TRIM(ic.polio_cases), '') AS UNSIGNED)        AS polio_cases,
    CAST(NULLIF(TRIM(ic.cases_guinea_worm), '') AS UNSIGNED)  AS cases_guinea_worm,

    CAST(NULLIF(TRIM(ic.Number_rabies), '') AS DOUBLE)        AS number_rabies,
    CAST(NULLIF(TRIM(ic.Number_malaria), '') AS DOUBLE)       AS number_malaria,
    CAST(NULLIF(TRIM(ic.Number_hiv), '') AS DOUBLE)           AS number_hiv,
    CAST(NULLIF(TRIM(ic.Number_tuberculosis), '') AS DOUBLE)  AS number_tuberculosis,

    CAST(NULLIF(TRIM(ic.Number_smallpox), '') AS UNSIGNED)    AS number_smallpox,
    CAST(NULLIF(TRIM(ic.Number_cholera_cases), '') AS UNSIGNED) AS number_cholera_cases
    FROM pandemic.infectious_cases ic
    JOIN pandemic.countries c
    ON c.entity = ic.Entity
    AND ((c.code = ic.Code) OR (c.code IS NULL AND ic.Code IS NULL));

    Переношу дані з infectious_cases в нову нормовану таблицю infectious_cases_norm. Використовую перевірку NULLIF для того щоб уникнути проблем з пропущеними даними


Крок 3:
    - SELECT
        c.id AS entity_id, c.entity, c.code,
        AVG(icn.number_rabies) AS avg_rabies,
        MIN(icn.number_rabies) AS min_rabies,
        MAX(icn.number_rabies) AS max_rabies,
        SUM(icn.number_rabies) AS sum_rabies

    FROM pandemic.infectious_cases_norm icn
    JOIN pandemic.countries c
        ON c.id = icn.entity_id
    WHERE icn.number_rabies IS NOT NULL
    GROUP BY c.id, c.entity, c.code
    ORDER BY
        avg_rabies DESC
    LIMIT 10;

    Використав JOIN нових таблиць і в них отримав середнє, мінімальне, максимальне і суму number_rabies, відсортував за спаданням для avg_rabies і вививі лише перші 10.

Крок 4:
    - SELECT
    icn.year,
    STR_TO_DATE(CONCAT(icn.year, '-01-01'), '%Y-%m-%d') AS year_start_date,
    CURDATE() AS today_date,
    TIMESTAMPDIFF(
        YEAR,
        STR_TO_DATE(CONCAT(icn.year, '-01-01'), '%Y-%m-%d'),
        CURDATE()
    ) AS year_diff
    FROM pandemic.infectious_cases_norm icn
    LIMIT 10;
    Створив дату першого січня відповідного року, отримав поточну дату і обчислив різницю між датами

Крок 5:
    DROP FUNCTION IF EXISTS year_diff_from_now;

    Видаляю функцію якщо вже існує

    DELIMITER $$

    CREATE FUNCTION year_diff_from_now(input_year INT)
    RETURNS INT
    DETERMINISTIC
    BEGIN
    RETURN TIMESTAMPDIFF(
        YEAR,
        STR_TO_DATE(CONCAT(input_year, '-01-01'), '%Y-%m-%d'),
        CURDATE()
    );
    END$$

    DELIMITER ;

    Створюю функцію

    SELECT
    year, year_diff_from_now(year) AS year_diff
    FROM pandemic.infectious_cases_norm
    LIMIT 10;

    Використання функції