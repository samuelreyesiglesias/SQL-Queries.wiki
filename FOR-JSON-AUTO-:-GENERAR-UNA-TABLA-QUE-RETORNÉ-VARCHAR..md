Esto funciona para poder retornar 
una cadena de caracteres que luego
se almacena en formato json en una variable.




DECLARE @Json nvarchar(MAX) = (
    SELECT name, surname  
    FROM emp  
    FOR JSON AUTO
);