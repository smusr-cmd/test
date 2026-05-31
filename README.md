2) Вывести имя, фамилию сотрудника, магазин, в котором он сегодня работает

WITH
today() AS current_date

,filtered_date_active_shops AS ( --выбираем только активные магазины

        SELECT
            	id,
            	name
        FROM Dim_outlets
        WHERE date_from <= current_date
		AND (date_to >= current_date OR date_to IS NULL)
    )

,filtered_date_active_employees AS ( --выбираем только активных сотрудников

	SELECT
		dim_outlet_id,
		first_name,
		last_name
        FROM Dim_employees
        WHERE date_from <= current_date
          AND (date_to >= current_date OR date_to IS NULL)
    )
    
,merged_tables AS ( --объединяем данные

        SELECT
		o.id,
		o.name AS outlet_name,
		e.first_name,
		e.last_name
        FROM filtered_date_active_shops AS o
        JOIN filtered_date_active_employees AS e
            ON o.id = e.dim_outlet_id
    )

SELECT
	first_name,
	last_name,
	id,
	outlet_name AS shop

FROM merged_tables;
