Přehled použitých SOAP zpráv pro jednotlivé agendy/stránky:

## Přihlášení

## Rezervace

[WarehouseItemAllBorrowable](https://test-is.skaut.cz/JunakWebservice/Material.asmx?op=WarehouseItemAllBorrowable) - načtení majetku, který je k dispozici k zapůjčení
* **Parametry zprávy:**
 * ID_Login
 * ID_Application
 * IsInStock: false
 * IsCommercial: false 

![Minimal working example - WarehouseItemAllBorrowable](images/WarehouseItemAllBorrowable.png)

[WarehouseItemReservationInsert](https://test-is.skaut.cz/JunakWebservice/Material.asmx?op=WarehouseItemReservationInsert) - žádost o rezervaci
* **Parametry zprávy:**
 * Pozor, argumenty je nutno obalit do `warehouseItemReservation`
 * ID_Login
 * ID: (= app id)
 * ID_Unit: (kam bude pujceno)
 * ID_User: (uzivatel, ktery si pujcuje)
 * ID_Warehouse: (sklad, ve kterem se nachazi predmet nyni)
 * ID_WarehouseItem: (id predmetu)
 * ID_UnitOrigin: (jednotka, ktere predmet patri)
 * EstimatedStartDate: (datum)
 * Person: (jméno)

![Minimal working example - WarehouseItemReservationInsert](images/WarehouseItemReservationInsert.png)

## Načtení skladu jednotky a majetku v nich

## Načtení majetku

[WarehouseItemDetail](https://test-is.skaut.cz/JunakWebservice/Material.asmx?op=WarehouseItemDetail) - detail položky majetku
* Parametry zprávy:
 * ID_Login: 
 * ID: (identifikátor předmětu)

![Minimal working example - WarehouseItemDetail](images/WarehouseItemDetail.png)

## Inventarizace