Přehled použitých SOAP zpráv pro jednotlivé agendy/stránky:

## Přihlášení

## Rezervace

[WarehouseItemAllBorrowable](https://test-is.skaut.cz/JunakWebservice/Material.asmx?op=WarehouseItemAllBorrowable) - načtení majetku, který je k dispozici k zapůjčení
* Parametry zprávy (minimal working example):
 * ID_Login
 * ID_Application
 * IsInStock: false
 * IsCommercial: false 


[WarehouseItemReservationInsert](https://test-is.skaut.cz/JunakWebservice/Material.asmx?op=WarehouseItemReservationInsert) - žádost o rezervaci
* Parametry zprávy (minimal working example):
 * ID_Login: dd0d7da7-e1a5-480a-838a-c402190807c2
 * ID: ef34247c-6f84-4b29-8b97-81add0c5bdbf (= app id)
 * ID_Unit: 23201
 * ID_User: 1939
 * ID_Warehouse: 30
 * ID_WarehouseItem:  17
 * ID_UnitOrigin: 23201
 * EstimatedStartDate: 20180510
 * Person: jméno

## Načtení skladu jednotky a majetku v nich

## Inventarizace