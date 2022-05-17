Welcome to the SQL-Queries wiki!


--Usar para cuando un campo a evaluar en caso que retorne null, este sera sustituido por el segundo parametro que pasemos a la Funcion IsNull
SELECT ISNULL(NULL,'0');

--ISNUMERIC es una funcion que recibe un valor y este analiza si es numerico retornando 1 si es verdadero o 0 si es falso.
SELECT CAST(ISNUMERIC(2) AS VARCHAR(1));

--SELECCIONAR EL HOST NAME
SELECT HOST_NAME ();

--SELECCIONAR EL  HOST ID.
SELECT HOST_ID ()  



CROSS JOIN , SIRVE PARA UNIR DATOS DE TABLAS CRUZAR DATOS.

--https://www.sqlshack.com/sql-cross-join-with-examples/