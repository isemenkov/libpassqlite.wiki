### Table of contents

- [About](#about)
- [Create](#create)
- [Column type](#column-type)
  - [Id](#id)
  - [Float](#float)
  - [Integer](#integer)
  - [Text](#text)
  - [Blob](#blob)
- [Column modificator](#column-modificator)
  - [Autoincrement](#autoincrement)
  - [NotNull](#notnull)
  - [Unique](#unique)
- [Clear](#clear)



### About

[SQLite3Schema](https://github.com/isemenkov/libpassqlite/blob/master/source/builder/sqlite3.schema.pas) is class to working with database table schema.



### Create

A new schema can be created by call its constructor.

```pascal
constructor Create;
```

###### Example

```pascal
uses
  sqlite3.schema;
  
var
  schema : TSQLite3Schema;
  
begin
  schema := TSQLite3Schema.Create;
  
  FreeAndNil(schema);
end;
```



### Column type

SQLite3 database contains several types of table column.

#### Id

It is not real column type. This function add [integer](#integer) column with [autoincrement](#autoincrement) and primary key modificators.

```pascal
function Id (AColumnName : String = 'id') : TSQLite3Schema;
```

###### Example

```pascal
uses
  sqlite3.schema;
  
var
  schema : TSQLite3Schema;
  
begin
  schema := TSQLite3Schema.Create;
  schema.Id;
  
  FreeAndNil(schema);
end;
```

#### Float

Add new float type column. Details on [SQLite C/C++ API page](https://www.sqlite.org/datatype3.html#affinity).

```pascal
function Float (AColumnName : String) : TSQLite3Schema;
```

###### Example

```pascal
uses
  sqlite3.schema;
  
var
  schema : TSQLite3Schema;
  
begin
  schema := TSQLite3Schema.Create;
  schema.Id.Float('value');
  
  FreeAndNil(schema);
end;
```

#### Integer

Add new integer type column. Details on [SQLite C/C++ API page](https://www.sqlite.org/datatype3.html#affinity).

```pascal
function Integer (AColumnName : String) : TSQLite3Schema;
```

###### Example

```pascal
uses
  sqlite3.schema;
  
var
  schema : TSQLite3Schema;
  
begin
  schema := TSQLite3Schema.Create;
  schema.Id.Integer('value');
  
  FreeAndNil(schema);
end;
```

#### Text

Add new string type column. Details on [SQLite C/C++ API page](https://www.sqlite.org/datatype3.html#affinity).

```pascal
function Text (AColumnName : String) : TSQLite3Schema;
```

###### Example

```pascal
uses
  sqlite3.schema;
  
var
  schema : TSQLite3Schema;
  
begin
  schema := TSQLite3Schema.Create;
  schema.Id.Text('value');
  
  FreeAndNil(schema);
end;
```

#### Blob

Add new binary blob type column. Details on [SQLite C/C++ API page](https://www.sqlite.org/datatype3.html#affinity).

```pascal
function Blob (AColumnName : String) : TSQLite3Schema;
```

###### Example

```pascal
uses
  sqlite3.schema;
  
var
  schema : TSQLite3Schema;
  
begin
  schema := TSQLite3Schema.Create;
  schema.Id.Blob('value');
  
  FreeAndNil(schema);
end;
```



### Column modificator

SQLite3 database contains several modificators for table column. 

#### Autoincrement

Set column as autoincrement value. Details on [SQLite C/C++ API page](https://www.sqlite.org/autoinc.html).

```pascal
function Autoincrement : TSQLite3Schema;
```

Modificator is added to the last adding column element.

###### Example

```pascal
uses
  sqlite3.schema;
  
var
  schema : TSQLite3Schema;
  
begin
  schema := TSQLite3Schema.Create;
  schema.Integer('id').Autoincrement;
  
  FreeAndNil(schema);
end;
```

#### NotNull

Set column as not nullable value. Details on [SQLite C/C++ API page](https://www.sqlite.org/lang_createtable.html).

```pascal
function NotNull : TSQLite3Schema;
```

Modificator is added to the last adding column element.

###### Example

```pascal
uses
  sqlite3.schema;
  
var
  schema : TSQLite3Schema;
  
begin
  schema := TSQLite3Schema.Create;
  schema.Id.Integer('value').NotNull;
  
  FreeAndNil(schema);
end;
```

#### Unique

Set column with unique constrains. Details on [SQLite C/C++ API page](https://www.sqlite.org/lang_createtable.html).

```pascal
function Unique : TSQLite3Schema;
```

Modificator is added to the last adding column element.

###### Example

```pascal
uses
  sqlite3.schema;
  
var
  schema : TSQLite3Schema;
  
begin
  schema := TSQLite3Schema.Create;
  schema.Id.Integer('value').Unique;
  
  FreeAndNil(schema);
end;
```



### Clear

Delete all columns from scheme.

```pascal
procedure Clear;
```

###### Example

```pascal
uses
  sqlite3.schema;
  
var
  schema : TSQLite3Schema;
  
begin
  schema := TSQLite3Schema.Create;
  schema.Clear;
  
  FreeAndNil(schema);
end;
```