# LemonDB Developer's Reference
If you are interested in this small course project, the following information would help.
## Organization of LemonDB
LemonDB performs fast parallel queries by utilizing the thread pool architecture. Besides a controlling thread, all queries are enqueued into a waiting list and automatically taken and performed by idle threads in the thread pool. In case that individual queries could be performed in parallel, all threads of execution of that single query could also be enqueued into the waiting list and get picked up by the thread pool. LemonDB features a query scheduler to ensure that no read operation on a table is performed before write, and no two threads are writing to the same table at the same time.
## Memory Structure of LemonDB
LemonDB is in-memory, meaning that the table is first loaded into memory before any operations are peformed. In memory, the key-value tuples are stored by `std::vector` unsorted, to provide fast random access. the tuples, or more precisely, rows, are the stored into another `std::vector` consisting of vectors, unsorted. In order to provide O(1) access by key name and field name, field indexes and row indexes are mapped to corresponding field names and keys by a hash table provided by `std::unordered_map`.  
To access and perform modifications on the table:
```cpp
#include "src/db/Table.h"

// before any operations, first get a database handle
Database &db = Database::getInstance();

// get table instance by table name
auto &table = db[tableName];

// select a particular row by key name
auto &row = table[keyName];

// select a particular element in that row by field (column) name
auto &value = row[columnName];
```
## Registering a new query type for LemonDB
```cpp
// src/query/Query.h

class Query {
    ...
};

class ComplexQuery: public Query {
    ...
};
```
All data manipulation queries are inherited from the `ComplexQuery` class, and returns a `std::shared_ptr` pointing to a query result-type.  
In order to register a new query for LemonDB, you should: 
 - Declare your query in a header file under `src/query/data` (or `management`, if you want to implement advanced features)  
 Synopsis:
 ```cpp
 // src/query/data/MyCustomQuery.h
 #include "src/query/Query.h"
 
 class MyCustomQuery: public ComplexQuery {
     ...
 };
 ```
 - Register your query at `QueryBuilder.cpp`.  
 Synopsis:
 ```cpp
 // src/query/QueryBuilder.cpp
 #include "data/MyCustomQuery.h"
 
 Query::Ptr ComplexQueryBuilder::tryExtractQuery(TokenizedQueryString &query) {
     if (operation == "MYCUSTOMQUERY")
         return std::make_unique<MyCustomQuery>(
             this->targetTable, this->operandToken, this->conditionToken);
 }
 ```
 - **At least** implement `MyCustomQuery::execute()` in `MyCustomQuery.cpp`.
 - Don't forget to add your source file to CMakeList!
## Make use of the parallel structure of LemonDB
Prior execution, the query scheduler would determine how much threads your query can use. It would be passed to your custom `execute()` method as an integer parameter. You should make use of LemonDB's thread pool structure (as it already tries to utilize all cores on the host system) instead of creating threads on your own, which may slow the system down on systems that have less cores.  
In order to register your worker threads to the thread pool, you should `#include "src/utils/threadPool.h"`.  
Synopsis:
```cpp
// src/query/data/MyCustomQuery.cpp
#include "../../utils/threadPool.h"
extern ThreadPool threadPool;

void MyCustomQuery::workerThread(Args ...args) {
    ...
}

QueryResult::Ptr MyCustomQuery::execute(int yourDesignatedThreads) {
    auto x = threadPool.enqueueTask(workerThread, ...); // put your arguments here!
}
```
Tips
1. You may need to define your `workerThread()` method as `static` so that you can get the function pointer directly.
2. The return type of `enqueueTask` is a `std::future` object that you __should__ use `get()` to make sure the task has finished. It is similar to `std::thread::join()`.
3. Since the base class `Query` declare functions as `noexcept`, all the functions derived from it should also be `noexcept`.

## Possible improvement 
These improvements are not applied now because of time limitations.
- Move query scheduler to thread pool such that queries can run parallel with the scheduler, less time wasted on scheduling. Test result from shows huge time wasted on scheduling.
- Modify the query scheduler to support simutaneous read and write on same table
- Test different performance of different `slice` (division of large arrays) because of lack of time and bare metal to test how to make good use of cache.
- Bind threads with cores (Not supported in C++ library yet, but may be supported in newer standard). Test result shows huge waste on core switching.
- Automatically decide the number of threads based on table size.
- Test performance of some query with different methods in various table sizes (eg. different sorting algorithms in `DELETE`).
- Some query is now in single thread because due to testing, the single version is faster than it. Future study is needed to figure out the reason.