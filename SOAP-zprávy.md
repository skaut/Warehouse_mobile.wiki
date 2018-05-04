Přehled použitých SOAP zpráv pro jednotlivé agendy/stránky:

## Přihlášení

## Rezervace

[WarehouseItemAllBorrowable](https://test-is.skaut.cz/JunakWebservice/Material.asmx?op=WarehouseItemAllBorrowable) - načtení majetku, který je k dispozici k zapůjčení
* Parametry zprávy (minimal working example):
 * ID_Login
 * ID_Application
 * IsInStock: false
 * IsCommercial: false 

![Minimal working example - WarehouseItemAllBorrowable](images/WarehouseItemAllBorrowable.png)

[WarehouseItemReservationInsert](https://test-is.skaut.cz/JunakWebservice/Material.asmx?op=WarehouseItemReservationInsert) - žádost o rezervaci
* Parametry zprávy (minimal working example):
 * Pozor: Nutno obalit do warehouseItemReservation
 * ID_Login: 
 * ID: (= app id)
 * ID_Unit: 23201 (kam bude pujceno)
 * ID_User: 1939 (uzivatel, ktery si pujcuje)
 * ID_Warehouse: 30 (sklad, ve kterem se nachazi predmet nyni)
 * ID_WarehouseItem:  17 (id predmetu)
 * ID_UnitOrigin: 23201 (jednotka, ktere predmet patri)
 * EstimatedStartDate: (datum)
 * Person: (jméno)

## Načtení skladu jednotky a majetku v nich

## Načtení majetku

[WarehouseItemDetail]() - detail položky majetku
* Parametry zprávy (minimal working example):
 * ID_Login: 
 * ID: (identifikátor předmětu)


## Inventarizace