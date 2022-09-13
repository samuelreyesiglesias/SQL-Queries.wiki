 DECLARE @Student AS TABLE(

  [id] int identity not null,

  [Name] VARCHAR(100),

  [Surnames] VARCHAR(100)

 );




 DECLARE @Salida AS TABLE(

	id int,

	[Name] varchar(100),

	Surnames varchar(100)

 );




 insert into @Student([Name],[Surnames])

 OUTPUT inserted.id,inserted.[Name],inserted.Surnames INTO @Salida 

 Values('Samuel','Reyes');



 insert into @Student([Name],[Surnames]) Values('Santiago','Reyes');

 select * from @Student;


 
 select [Name] From @Salida;

