Analisis de data usando misma tabla SQL Server!





`DROP TABLE IF EXISTS #TESTTABLETMP`
 `SELECT `
 `'SmartPhone' as Dispositivo,`
 `'Android' as Sistema,`
 `'Electronico' as Tipo,`
 `'Samsung' as Marca,`
 `250 as Precio `
 `INTO #TESTTABLETMP`
 `UNION ALL `
 `SELECT `
 `'SmartPhone' as Dispositivo,`
  `'Android' as Sistema,`
  `'Electronico' as Tipo,`
  `'Samsung' as Marca,`
 `270 as Precio `
  `UNION ALL `
 `SELECT `
 `'SmartPhone' as Dispositivo,`
  `'IOS' as Sistema,`
  `'Electronico' as Tipo,`
  `'Iphone' as Marca,`
 `1200 as Precio `
 `UNION ALL `
 `SELECT `
 `'SmartPhone' as Dispositivo,`
  `'Android' as Sistema,`
  `'Electronico' as Tipo,`
  `'Samsung' as Marca,`
 `400 as Precio `





 `SELECT * FROM #TESTTABLETMP T1`
 `INNER JOIN #TESTTABLETMP T2`
 `ON T1.Marca=T2.Marca AND T1.Precio<>t2.Precio`
 `where T1.Sistema='Android'`