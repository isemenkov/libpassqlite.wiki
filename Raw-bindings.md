### Table of contents

- [About](#about)
- [Create database](#create-database)
  - [Errors processing](#errors-processing)
- [Run query](#run-query)
  - [Create new table](#create-new-table)
  - [Select data](#select-data)
  - [Insert data](#insert-data)
- [Object wrapper](#object-wrapper)

### About

`libpassqlite` unit contains raw binding for [SQLite3](https://www.sqlite.org/index.html) library for [FreePascal](https://www.freepascal.org/) and [Delphi](https://www.embarcadero.com/products/delphi) compilers.

Detail information about SQLite3 API presents on [SQLite3 C/C++ API](https://www.sqlite.org/cintro.html) page.



### Create database

Create new or open exists database file possible by using `sqlite3_open_v2` function. Details on [SQLite C/C++ API page](https://www.sqlite.org/c3ref/open.html).

```pascal
function sqlite3_open_v2(const filename : PAnsiChar; ppDb : ppsqlite3; flags :
  Integer; const zVfs : PAnsiChar) : Integer;
```

Opened database at end closes by `sqlite3_close_v2` function. Details on [SQLite C/C++ API page](https://www.sqlite.org/c3ref/close.html).

```pascal
function sqlite3_close_v2(handle : psqlite3) : Integer;
```

###### Example

```pascal
uses
  SysUtils, libpassqlite, utils.api.cstring;
  
var
  handle : psqlite3;
  
begin
  if sqlite3_open_v2(API.CString.Create('database').ToPAnsiChar, @Handle,
    SQLITE_OPEN_CREATE or SQLITE_OPEN_READWRITE, nil) <> SQLITE_OK then
    { Oops! Something wrong. }
    
  if sqlite3_close_v2(handle) <> SQLITE_OK then
    { Oops! Something wrong. }
end;
```

`sqlite3_open_v2` function needs c-string parameter for database name. For comfortable working with c-strings in pascal exists [c-string wrapper](https://github.com/isemenkov/pascalutils/wiki/API.CString).

#### Errors processing

Many SQLite3 API functions returns error code. For comfortable working with error codes exists [TArrayErrorsStack](https://github.com/isemenkov/pascalutils/wiki/TArrayErrorsStack) and [TListErrorsStack](https://github.com/isemenkov/pascalutils/wiki/TListErrorsStack) containers.

###### Example

```pascal
uses
  SysUtils, libpassqlite, utils.api.cstring, utils.errorsstack;
 
type
  TSQLiteErrors = {$IFDEF FPC}specialize{$ENDIF} TListErrorsStack<Integer>;
 
var
  errors : TSQLiteErrors;
  handle : psqlite3;
  
begin
  errors.Push(sqlite3_open_v2(API.CString.Create('database').ToPAnsiChar, @Handle,
    SQLITE_OPEN_CREATE or SQLITE_OPEN_READWRITE, nil));
  
  if errors.count > 0 then
    ;
  
  erorrs.Push(sqlite3_close_v2(handle));
  
  if errors.count > 0 then
    ;
end;
```



### Run query

Run database sql query possible by using `sqlite3_prepare_v3`, `sqlite3_step` functions. Details on [SQLite C/C++ API page](https://www.sqlite.org/c3ref/prepare.html).

```pascal
function sqlite3_prepare_v3(db : psqlite3; const zSql : PAnsiChar; nByte :
  Integer; prepFlags : Cardinal; ppStmt : ppsqlite3_stmt; const pzTail :
  PAnsiChar) : Integer;
```

`sqlite3_prepare_v3` function needs c-string parameter for query. For comfortable working with c-strings in pascal exists [c-string wrapper](https://github.com/isemenkov/pascalutils/wiki/API.CString).

```pascal
function sqlite3_step(pStmt : psqlite3_stmt) : Integer;
```

Opened database query statement at end closes by `sqlite3_finalize` function. Details on [SQLite C/C++ API page](https://www.sqlite.org/c3ref/finalize.html).

```pascal
function sqlite3_finalize(pStmt : psqlite3_stmt) : Integer;
```

###### Example

```pascal
uses
  SysUtils, libpassqlite, utils.api.cstring;
  
var
  handle : psqlite3;
  statementHandle : psqlite3_stmt;
  query : API.CString;
  
begin
  { Create or open database file. }
  if sqlite3_open_v2(API.CString.Create('database').ToPAnsiChar, @Handle,
    SQLITE_OPEN_CREATE or SQLITE_OPEN_READWRITE, nil) <> SQLITE_OK then
    { Oops! Something wrong. }
    
  { Prepare sql query. }
  query := API.CString.Create('SELECT * FROM sqlite_master;');
  if sqlite3_prepare_v3(handle, query.ToPAnsiChar, query.Length,
    SQLITE_PREPARE_NORMALIZE, @statementHandle, nil) <> SQLITE_OK then
    { Oops! Something wrong. } 
  
  { Run sql query. }
  if sqlite3_step(statementHandle) <> SQLITE_DONE then
    { Oops! Something wrong. }
  
  { Clear database sql statement. }
  if sqlite3_finalize(statementHandle) <> SQLITE_OK then
    { Oops! Something wrong. }
  
  { Close database. }
  if sqlite3_close_v2(handle) <> SQLITE_OK then
    { Oops! Something wrong. }
end;
```

#### Create new table

###### Example

```pascal
uses
  SysUtils, libpassqlite, utils.api.cstring;
  
var
  handle : psqlite3;
  statementHandle : psqlite3_stmt;
  query : API.CString;
  
begin
  { Create or open database file. }
  if sqlite3_open_v2(API.CString.Create('database').ToPAnsiChar, @Handle,
    SQLITE_OPEN_CREATE or SQLITE_OPEN_READWRITE, nil) <> SQLITE_OK then
    { Oops! Something wrong. }
    
  { Prepare sql query. }
  query := API.CString.Create('CREATE TABLE table_name (id INTEGER PRIMARY KEY, ' +
    'value TEXT NOT NULL);');
  if sqlite3_prepare_v3(handle, query.ToPAnsiChar, query.Length,
    SQLITE_PREPARE_NORMALIZE, @statementHandle, nil) <> SQLITE_OK then
    { Oops! Something wrong. } 
  
  { Run sql query. }
  if sqlite3_step(statementHandle) <> SQLITE_DONE then
    { Oops! Something wrong. }
  
  { Clear database sql statement. }
  if sqlite3_finalize(statementHandle) <> SQLITE_OK then
    { Oops! Something wrong. }
  
  { Close database. }
  if sqlite3_close_v2(handle) <> SQLITE_OK then
    { Oops! Something wrong. }
end;
```

#### Select data

To read data from database exists `sqlite3_column_int`, `sqlite_column_text`, etc functions. Details on [SQLite C/C++ API page](https://www.sqlite.org/c3ref/stmt.html).

Functions that returns string data return PByte type. For this reason first need change data type to PAnsiString. For comfortable working with c-strings in pascal exists [c-string wrapper](https://github.com/isemenkov/pascalutils/wiki/API.CString).

```pascal
API.CString.Create(PAnsiChar(sqlite3_column_text(StatementHandle, 0)))
  .ToString
```

###### Example

```pascal
uses
  SysUtils, libpassqlite, utils.api.cstring;
  
var
  handle : psqlite3;
  statementHandle : psqlite3_stmt;
  query : API.CString;
  
begin
  { Create or open database file. }
  if sqlite3_open_v2(API.CString.Create('database').ToPAnsiChar, @Handle,
    SQLITE_OPEN_CREATE or SQLITE_OPEN_READWRITE, nil) <> SQLITE_OK then
    { Oops! Something wrong. }
    
  { Prepare sql query. }
  query := API.CString.Create('SELECT * FROM table_name');
  if sqlite3_prepare_v3(handle, query.ToPAnsiChar, query.Length,
    SQLITE_PREPARE_NORMALIZE, @statementHandle, nil) <> SQLITE_OK then
    { Oops! Something wrong. } 
  
  { Run sql query and get row. }
  while sqlite3_step(statementHandle) = SQLITE_ROW do
  begin
    writeln(API.CString.Create(PAnsiChar(sqlite3_column_text(StatementHandle, 1)))
    .ToString);
  end;
  
  { Clear database sql statement. }
  if sqlite3_finalize(statementHandle) <> SQLITE_OK then
    { Oops! Something wrong. }
  
  { Close database. }
  if sqlite3_close_v2(handle) <> SQLITE_OK then
    { Oops! Something wrong. }
end;
```

#### Insert data

It is safer to insert new data into the database by data binding instead of set them into sql query. For this using `sqlite_bind_int`, `sqlite_bind_text`, etc functions. Details on [SQLite C/C++ API page](https://www.sqlite.org/c3ref/stmt.html).

For text bindings, it is important to not change or delete the string until run the query. With [API.CString](https://github.com/isemenkov/pascalutils/wiki/API.CString) object may use [ToUniquePAnsiChar](https://github.com/isemenkov/pascalutils/wiki/API.CString#touniquepansichar) method.

```pascal
sqlite3_bind_text(StatementHandle, 0, 
    API.CString.Create(StrData).ToUniquePAnsiChar, Length(StrData), nil)
```

###### Example

```pascal
uses
  SysUtils, libpassqlite, utils.api.cstring;
  
var
  handle : psqlite3;
  statementHandle : psqlite3_stmt;
  query : API.CString;
  str : API.CString;
  
begin
  { Create or open database file. }
  if sqlite3_open_v2(API.CString.Create('database').ToPAnsiChar, @Handle,
    SQLITE_OPEN_CREATE or SQLITE_OPEN_READWRITE, nil) <> SQLITE_OK then
    { Oops! Something wrong. }
    
  { Prepare sql query. }
  query := API.CString.Create('INSERT INTO table_name (value) VALUES (?);');
  if sqlite3_prepare_v3(handle, query.ToPAnsiChar, query.Length,
    SQLITE_PREPARE_NORMALIZE, @statementHandle, nil) <> SQLITE_OK then
    { Oops! Something wrong. } 
  
  { Bind text data. }
  str := API.CString.Create('string');
  if sqlite3_bind_text(statementHandle, 0, str.ToUniquePAnsiChar,
    str.Length, nil) <> SQLITE_OK then
    { Oops! Something wrong. }
    
  { Run sql query. }
  if sqlite3_step(statementHandle) <> SQLITE_DONE then
    { Oops! Something wrong. }
  
  { Clear database sql statement. }
  if sqlite3_finalize(statementHandle) <> SQLITE_OK then
    { Oops! Something wrong. }
  
  { Close database. }
  if sqlite3_close_v2(handle) <> SQLITE_OK then
    { Oops! Something wrong. }
end;
```



### Object wrapper

For comfortable works with database possible use [TSQLite3Database](https://github.com/isemenkov/libpassqlite/wiki/TSQLite3Database) object.