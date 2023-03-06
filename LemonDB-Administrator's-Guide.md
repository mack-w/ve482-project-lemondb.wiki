# LemonDB Administrator's Guide
Here are some conventions followed by LemonDB.
## LemonDB Table Format
LemonDB tables is stored in `text/plain` in space-seperated value (SSV) format. Sample table:
```
<tableName> <columnNumber>
KEY  <columnName1> <columnName2> <columnName3> ...
<key1> <value1> <value2> <value3> ...
...
```
LemonDB tables have extension name `.tbl`.
## Performing Automatic Queries
LemonDB has the option of reading queries from a query file. The file could either be assigned from the command line:
```bash
$ lemondb --listen /path/to/batch/job.query
```
or can be manually loaded by issuing the `LISTEN` query (if LemonDB is not compiled with `-DNDEBUG`):
```sql
> LISTEN /path/to/batch/job.query
```
LemonDB query files should have *exact the same format as standard input*. Example of a query file:
```sql
LOAD table1 table1.tbl;
SELECT column0 FROM table1 WHERE ( column1 > 1 );
QUIT;
```
Quit LemonDB by `QUIT` query, or sending EOF through standard input stream.   
In order to optimize for speed, all query manipulations in LemonDB are declared as `noexcept`. **It's thus the administrator's duty to ensure that they are entering a valid query entry in their query file**.    
More detail in `queryManual.pdf` in the Wiki repo.
## LemonDB Management Queries
 - `DUMP` dumps a particular table to local file for debugging purposes or for other programs to examine.
 - `DROP` removes a particular table from LemonDB memory.
 - `TRUNCATE` removes all entries of a particular table, but don't wipe out its existence from LemonDB memory.