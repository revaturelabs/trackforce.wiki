## Final ERD
![](https://github.com/revaturelabs/trackforce/blob/master/images/Database/FinalERD.png)

Sequences are avoided because of requirements specifying a need to ‘refresh’ the tables from application buttons. Using sequences resulted in conflicting primary / foreign keys since continual delete / repopulate would result in miss matching relationships between table ID’s. Although it was not implemented, to use dynamic data (sales force) that utilizes sequences, drop and recreate sequences on each script call, and ensure data is always provided in the same order.


***

* Drop order for smooth operation

***

**Refer to DropOrder.sql**

***

* placement and interview tables are not referenced in any other table, these start the chain
* associate becomes free after interview and placement, and thus it should be next
* after batch is dropped next, all other look-up tables become un referenced
* role and user are for login, and thus should be left alone

