Welcome to the gp_otus_hw7 wiki!
Факты:

line_items,
orders.
Измерения:

customers,
regions,
nations,
suppliers,
parts,
part_supps,
part_versions.

**СНЕЖИНКА**

Снежинка - запрос1
<img width="952" height="727" alt="image" src="https://github.com/user-attachments/assets/e2cd28ba-cebc-4276-9f0b-6003c1177d78" />


Снежинка - запрос2
<img width="952" height="711" alt="image" src="https://github.com/user-attachments/assets/db408e09-f7dd-4ec1-8db2-5ae4a42bee3c" />


Снежинка - запрос3
<img width="985" height="743" alt="image" src="https://github.com/user-attachments/assets/aba39bec-20b4-422a-9ec9-b977c5b1880e" />



Снежинка - запрос4
<img width="1079" height="646" alt="image" src="https://github.com/user-attachments/assets/aa74b856-46eb-4112-b4e6-da2ed87bd68f" />


Снежинка -запрос 5
<img width="1075" height="813" alt="image" src="https://github.com/user-attachments/assets/c0a1b9a1-8a43-406e-823e-7e69e11253c3" />

**Исправление ошибки в скрипте**

`-- truncate Hub_LineItem;`
    `insert into Hub_LineItem (LineItem_HashKey, LineItemID, LoadDate, RecordSource)`
    `select md5(row(L_ORDERKEY, L_LINENUMBER) ::text),`
        `-- md5(row(L_ORDERKEY, L_PARTKEY, L_SUPPKEY, L_LINENUMBER) ::text),`
        `L_LINENUMBER,`
        `now(),`
        `'source_hw'`
    `from lineitem;`


`-- truncate Link_Order_LineItem;`
    `insert into Link_Order_LineItem (`
        `Link_HashKey, Order_HashKey, LineItem_HashKey,`
        `LoadDate, RecordSource`
    `)`
    `select MD5(CONCAT(MD5(CAST(l_orderkey AS TEXT)), MD5(CAST(l_linenumber AS TEXT)))) AS Link_HashKey,`
        `MD5(CAST(l_orderkey AS TEXT)) AS Order_HashKey,`
        `md5(row(L_ORDERKEY, L_LINENUMBER) ::text) AS LineItem_HashKey,`
        `-- MD5(CAST(l_linenumber AS TEXT)) AS LineItem_HashKey,`
        `now(),`
        `'source_hw'`
    `from LINEITEM;`

`-- truncate Satellite_LineItem;`
    `INSERT INTO Satellite_LineItem (LineItem_HashKey, Quantity, Price, Discount, LoadDate, RecordSource)`
    `SELECT `
        `md5(row(L_ORDERKEY, L_LINENUMBER) ::text) AS LineItem_HashKey,`
        `-- MD5(CAST(l_linenumber AS TEXT)) AS LineItem_HashKey,`
        `l_quantity AS Quantity,`
        `l_extendedprice AS Price,`
        `l_discount AS Discount,`
        `now(),`
        `'source_hw'`
    `FROM LINEITEM;`

