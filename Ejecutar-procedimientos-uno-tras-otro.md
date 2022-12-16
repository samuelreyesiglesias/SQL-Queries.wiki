Si tengo varios procedimientos SQL, como los siguientes:

SERV_SP_MigrarConsumoVenta

SERV_SP_MigrarOrdenFabricacion

SERV_SP_MigrarMerma


como puedo hacer que cada uno se ejecute uno tras otro pero esperando el resultado de cada uno de los anteriores para pasar al siguiente?


Una forma sencilla de hacerlo es encapsular cada procedimiento en un bloque de código SQL, luego usar una sentencia IF para comprobar si el 

procedimiento anterior se ejecutó correctamente. Si se ejecutó correctamente, se ejecutará el siguiente procedimiento. Esto se puede hacer de la

 siguiente manera:



BEGIN

  EXEC SERV_SP_MigrarConsumoVenta;

  IF @@ERROR = 0

  BEGIN
    EXEC SERV_SP_MigrarOrdenFabricacion;

    IF @@ERROR = 0

    BEGIN

      EXEC SERV_SP_MigrarMerma;

    END 

  END

END