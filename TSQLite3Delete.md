### Table of contents

  * [About](#about)
  * [Create](#create)
  * [Where](#where)
    * [Where comparison operators](#where-comparison-operators)
      * [COMPARISON_EQUAL](#comparison_equal)
      * [COMPARISON_NOT_EQUAL](#comparison_not_equal)
      * [COMPARISON_LESS](#comparison_less)
      * [COMPARISON_GREATER](#comparison_greater)
      * [COMPARISON_LESS_OR_EQUAL](#comparison_less_or_equal)
      * [COMPARISON_GREATER_OR_EQUAL](#comparison_greater_or_equal)
      * [COMPARISON_NOT](#comparison_not)
    * [Where](#where-1)
    * [WhereNull](#wherenull)
    * [WhereNotNull](#wherenotnull)
    * [AndWhere](#andwhere)
    * [AndWhereNull](#andwherenull)
    * [AndWhereNotNull](#andwherenotnull)
    * [OrWhere](#orwhere)
    * [OrWhereNull](#orwherenull)
    * [OrWhereNotNull](#orwherenotnull)
* [Get](#get)

### About

[TSQLite3Delete](https://github.com/isemenkov/libpassqlite/blob/master/source/builder/sqlite3.delete.pas) class encapsulates the SQLite3 database delete query.

```pascal
uses
  sqlite3.delete;
  
type
  TSQLite3Delete = class
```



### Create

A new delete query can be created by call its constructor.

```pascal
constructor Create (AErrorsStack : PSQL3LiteErrorsStack; ADBHandle :
  ppsqlite3; ATableName : String);
```

###### Example

```pascal
uses
  libpassqlite, sqlite3.errors_stack, sqlite3.connection, sqlite3.delete;
  
var
  errors : TSQLite3ErrorsStack;
  handle : psqlite3;
  connection : TSQLite3DatabaseConnection;
  delete : TSQLite3Delete;
  
begin
  errors := TSQLite3ErrorsStack.Create;
  connection := TSQLite3DatabaseConnection.Create(@errors, @handle, 'database', 
    [SQLITE_OPEN_CREATE, SQLITE_OPEN_READWRITE]);
  delete := TSQLite3Delete.Create(@errors, @handle, 'table_name');
  
  FreeAndNil(delete);
  FreeAndNil(connection);
  FreeAndNil(errors); 
end;
```

Or use [TSQLite3Builder](https://github.com/isemenkov/libpassqlite/wiki/TSQLite3Builder) object.

```pascal
function Delete : TSQLite3Delete;
```

###### Example

```pascal
uses
  sqlite3.builder, sqlite3.table, sqlite3.delete;
  
var
  builder : TSQLite3Builder;
  delete : TSQLite3Delete;
  
begin
  builder := TSQLite3Builder.Create('database', [SQLITE_OPEN_CREATE, SQLITE_OPEN_READWRITE]);
  delete := builder.Table('table_name').Delete;
  
  FreeAndNil(builder);
end;
```



### Where

#### Where comparison operators

There are several comparison operators which can used in where clause.

```pascal
TWhereComparisonOperator = (
```

##### COMPARISON_EQUAL

Equal comparison operator.

```pascal
  COMPARISON_EQUAL,               { =   }
```

##### COMPARISON_NOT_EQUAL

Not equal comparison operator.

```pascal
  COMPARISON_NOT_EQUAL,           { <>  }
```

##### COMPARISON_LESS

Less comparison operator.

```pascal
  COMPARISON_LESS,                { <   }
```

##### COMPARISON_GREATER

Greater comparison operator.

```pascal
  COMPARISON_GREATER,             { >   }
```

##### COMPARISON_LESS_OR_EQUAL

Less or equal comparison operator.

```pascal
  COMPARISON_LESS_OR_EQUAL,       { <=  }
```

##### COMPARISON_GREATER_OR_EQUAL

Greater or equal comparison operator.

```pascal
  COMPARISON_GREATER_OR_EQUAL,    { >=  }
```

##### COMPARISON_NOT

Not comparison operator.

```pascal
  COMPARISON_NOT                  { IS NOT }
```

```pascal
);
```

#### Where

If a WHERE clause is specified, the WHERE expression is evaluated for  each row in the input data as a boolean expression. Only rows for which the WHERE clause expression evaluates to true are included from the dataset before continuing.  Rows are excluded from the result if the WHERE clause evaluates to either false or NULL. Details on [SQLite C/C++ API page](https://www.sqlite.org/lang_select.html).

```pascal
function Where (AColumnName : String; AComparison : 
  TWhereComparisonOperator; AValue : String) : TSQLite3Delete;
function Where (AColumnName : String; AComparison : 
  TWhereComparisonOperator; AValue : Integer) : TSQLite3Delete;
function Where (AColumnName : String; AComparison : 
  TWhereComparisonOperator; AValue : Double) : TSQLite3Delete;
```

For equal comparison operator there are present short form.

```pascal
function Where (AColumnName : String; AValue : String) : TSQLite3Delete;
function Where (AColumnName : String; AValue : Integer) : TSQLite3Delete;
function Where (AColumnName : String; AValue : Double) : TSQLite3Delete;
```

###### Example

```pascal
uses
  sqlite3.builder, sqlite3.table, sqlite3.delete;
  
var
  builder : TSQLite3Builder;
  delete : TSQLite3Delete;
  
begin
  builder := TSQLite3Builder.Create('database', [SQLITE_OPEN_CREATE, SQLITE_OPEN_READWRITE]);
  delete := builder.Table('table_name').Delete
    .Where('id', COMPARISON_GREATER, 2);
  
  FreeAndNil(builder);
end;
```

#### WhereNull

It is a short form of where clause with value equal `NULL` .

```pascal
function WhereNull (AColumnName : String) : TSQLite3Delete;
```

###### Example

```pascal
uses
  sqlite3.builder, sqlite3.table, sqlite3.delete;
  
var
  builder : TSQLite3Builder;
  delete : TSQLite3Delete;
  
begin
  builder := TSQLite3Builder.Create('database', [SQLITE_OPEN_CREATE, SQLITE_OPEN_READWRITE]);
  delete := builder.Table('table_name').Delete
    .WhereNull('value');
  
  FreeAndNil(builder);
end;
```

#### WhereNotNull

It is a short form of where clause with value not equal `NULL` .

```pascal
function WhereNotNull (AColumnName : String) : TSQLite3Delete;
```

###### Example

```pascal
uses
  sqlite3.builder, sqlite3.table, sqlite3.delete;
  
var
  builder : TSQLite3Builder;
  delete : TSQLite3Delete;
  
begin
  builder := TSQLite3Builder.Create('database', [SQLITE_OPEN_CREATE, SQLITE_OPEN_READWRITE]);
  delete := builder.Table('table_name').Delete
    .WhereNotNull('value');
  
  FreeAndNil(builder);
end;
```

#### AndWhere

Adds `AND WHERE` clause to query.

```pascal
 function AndWhere (AColumnName : String; AComparison : 
   TWhereComparisonOperator; AValue : String) : TSQLite3Delete;
 function AndWhere (AColumnName : String; AComparison : 
   TWhereComparisonOperator; AValue : Integer) : TSQLite3Delete;
 function AndWhere (AColumnName : String; AComparison : 
   TWhereComparisonOperator; AValue : Double) : TSQLite3Delete;
```

For equal comparison operator there are present short form.

```pascal
function AndWhere (AColumnName : String; AValue : String) : TSQLite3Delete;
function AndWhere (AColumnName : String; AValue : Integer) : TSQLite3Delete;
function AndWhere (AColumnName : String; AValue : Double) : TSQLite3Delete;
```

###### Example

```pascal
uses
  sqlite3.builder, sqlite3.table, sqlite3.delete;
  
var
  builder : TSQLite3Builder;
  delete : TSQLite3Delete;
  
begin
  builder := TSQLite3Builder.Create('database', [SQLITE_OPEN_CREATE, SQLITE_OPEN_READWRITE]);
  delete := builder.Table('table_name').Delete
    .Where('id', 2)
    .AndWhere('id', COMPARISON_GREATER, 5);
  
  FreeAndNil(builder);
end;
```

#### AndWhereNull

It is a short form of where clause with value equal `NULL` .

```pascal
function AndWhereNull (AColumnName : String) : TSQLite3Delete;
```

###### Example

```pascal
uses
  sqlite3.builder, sqlite3.table, sqlite3.delete;
  
var
  builder : TSQLite3Builder;
  delete : TSQLite3Delete;
  
begin
  builder := TSQLite3Builder.Create('database', [SQLITE_OPEN_CREATE, SQLITE_OPEN_READWRITE]);
  delete := builder.Table('table_name').Delete
    .Where('id', 2)
    .AndWhereNull('value');
  
  FreeAndNil(builder);
end;
```

#### AndWhereNotNull

It is a short form of where clause with value not equal `NULL` .

```pascal
function AndWhereNotNull (AColumnName : String) : TSQLite3Delete;
```

###### Example

```pascal
uses
  sqlite3.builder, sqlite3.table, sqlite3.delete;
  
var
  builder : TSQLite3Builder;
  delete : TSQLite3Delete;
  
begin
  builder := TSQLite3Builder.Create('database', [SQLITE_OPEN_CREATE, SQLITE_OPEN_READWRITE]);
  delete := builder.Table('table_name').Delete
    .Where('id', 2)
    .AndWhereNotNull('value');
  
  FreeAndNil(builder);
end;
```

#### OrWhere

Adds `OR WHERE` clause to query.

```pascal
function OrWhere (AColumnName : String; AComparison : 
  TWhereComparisonOperator; AValue : String) : TSQLite3Delete;
function OrWhere (AColumnName : String; AComparison : 
  TWhereComparisonOperator; AValue : Integer) : TSQLite3Delete;
function OrWhere (AColumnName : String; AComparison : 
  TWhereComparisonOperator; AValue : Double) : TSQLite3Delete;
```

For equal comparison operator there are present short form.

```pascal
function OrWhere (AColumnName : String; AValue : String) : TSQLite3Delete;
function OrWhere (AColumnName : String; AValue : Integer) : TSQLite3Delete;
function OrWhere (AColumnName : String; AValue : Double) : TSQLite3Delete;
```

###### Example

```pascal
uses
  sqlite3.builder, sqlite3.table, sqlite3.delete;
  
var
  builder : TSQLite3Builder;
  delete : TSQLite3Delete;
  
begin
  builder := TSQLite3Builder.Create('database', [SQLITE_OPEN_CREATE, SQLITE_OPEN_READWRITE]);
  delete := builder.Table('table_name').Delete
    .Where('id', 2)
    .OrWhere('id', COMPARISON_GREATER, 54);
  
  FreeAndNil(builder);
end;
```

#### OrWhereNull

It is a short form of where clause with value equal `NULL` .

```pascal
function OrWhereNull (AColumnName : String) : TSQLite3Delete;
```

###### Example

```pascal
uses
  sqlite3.builder, sqlite3.table, sqlite3.delete;
  
var
  builder : TSQLite3Builder;
  delete : TSQLite3Delete;
  
begin
  builder := TSQLite3Builder.Create('database', [SQLITE_OPEN_CREATE, SQLITE_OPEN_READWRITE]);
  delete := builder.Table('table_name').Delete
    .Where('id', 2)
    .OrWhereNull('value');
  
  FreeAndNil(builder);
end;
```

#### OrWhereNotNull

It is a short form of where clause with value not equal `NULL` .

```pascal
function OrWhereNotNull (AColumnName : String) : TSQLite3Delete;
```

###### Example

```pascal
uses
  sqlite3.builder, sqlite3.table, sqlite3.delete;
  
var
  builder : TSQLite3Builder;
  delete : TSQLite3Delete;
  
begin
  builder := TSQLite3Builder.Create('database', [SQLITE_OPEN_CREATE, SQLITE_OPEN_READWRITE]);
  delete := builder.Table('table_name').Delete
    .Where('id', 2)
    .OrWhereNotNull('value');
  
  FreeAndNil(builder);
end;
```



### Get

Run query and return number of deleted columns.

```pascal
function Get : Integer;
```

###### Example

```pascal
uses
  sqlite3.builder, sqlite3.table, sqlite3.delete;
  
var
  builder : TSQLite3Builder;
  
begin
  builder := TSQLite3Builder.Create('database', [SQLITE_OPEN_CREATE, SQLITE_OPEN_READWRITE]);
  builder.Table('table_name').Delete
    .Where('id', 2)
    .OrWhereNotNull('value')
    .Get;
  
  FreeAndNil(builder);
end;
```

