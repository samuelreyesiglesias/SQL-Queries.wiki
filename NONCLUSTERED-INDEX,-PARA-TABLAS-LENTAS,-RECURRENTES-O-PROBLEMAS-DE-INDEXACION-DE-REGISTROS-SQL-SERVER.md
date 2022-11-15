![image](https://user-images.githubusercontent.com/51006648/202016508-816d72ab-9cb0-4a53-9769-bfd865733b5e.png)

/*
Missing Index Details from SQLQuery96.sql - 192.168.1.109\SQLEXPRESS.ICGSAP_BD (ICGAdmin (77))
The Query Processor estimates that implementing the following index could improve the query cost by 97.9737%.
*/

/*
USE [ICGSAP_BD]
GO
CREATE NONCLUSTERED INDEX [<Name of Missing Index, sysname,>]
ON [dbo].[ICGSAP_TB_FacturaCab] ([DocDate],[tipo_documento])
INCLUDE ([DocEntry],[DocNum],[DocType],[DocDueDate],[CardCode],[TaxDate],[JrnlMemo],[U_TIPODOC],[U_NUMERODOC],[AlmacenICG],[SumApplied],[CreditSum],[CheckSum],[CashSum],[IdFacturaCabAnular],[NumAlbaran],[NumSerie],[FO],[Caja],[Z],[Procesado],[IdFacturaCabPayment],[Regla],[Total],[Propina],[Dto],[Observacion],[FechaCreacion],[IdUsuarioCreacion],[FechaActualizacion],[IdUsuarioActualizacion])
GO
*/
