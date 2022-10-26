 CREATE TABLE #ValidarDatos(ItemCode varchar(100))

 drop table #ValidarDatos
 

if object_id('tempdb..#ValidarDatos','U') is not null

 select * from  #ValidarDatos
