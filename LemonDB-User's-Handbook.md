# User's Handbook for LemonDB
LemonDB supports a subset of SQL queries. All queries are expected to be in UPPER CASE.  
To perform queries on databases, one must first load the database into LemonDB memory by issuing the `LOAD /path/to/the/database.tbl` query.  
## LemonDB Command Line Interface
LemonDB can be invoked by 
```bash
$ lemondb
```
Command line arguments that LemonDB recognizes:
 - `--threads N` implies running LemonDB with *N* threads, where `N` is an integer. While *N* < 0 or this flag is not present, LemonDB will try to guess how many threads to use from the host environment.
 - `--listen /path/to/batch/job.query` commands LemonDB to read a file and execute queries from that file. When this flag is not present and `NDEBUG` is defined during compilation process, LemonDB will refuse to start.
## LemonDB Query Format
Queries are in the format defined below.
```sql
OPERAND ( column1 column2 column3 ... ) FROM tableX WHERE ( columnX < 123 ) ( columnY > 456 ) ( condition3 ) ...;
```
Conditional `WHERE` statement is optional. Note that there is a space between all lexical tokens, including parenthesis.
## LemonDB Data Manipulation Queries
The detail is in `queryManual.pdf` in the Wiki repo.
- `DELETE` first selects all rows to be deleted and then replace them with the last element one by one in order to delete.
- `INSERT` inserts a new row tuple into the table. The row must be complete, there is no default value provided by LemonDB.
- `UPDATE` modifies one or more entries in key-value tuples in the table.
- `SELECT` selects all values from the table, given that they meet the conditional predicate.
- `SWAP` swaps two columns of the table.
- `DUPLICATE` stores all the rows to be copied and then copy them (and check whether there is a key conflict) after searching.
- `SUM` sums up values of columns of the table. If no condition is provided all values within a column would be calculated.
- `COUNT` checks the table and returns the apperance of given value in each of the columns.
- `MIN` checks the table and returns the minimum value in each requested column.
- `MAX` checks the table and returns the maximum value in each requested column.
- `ADD` sums up columns of the table and write the sum into another column, also inside the table.
- `SUB` subtracts columns of the table and write the result into another column, also inside the table.
