### Table of contents

- [About](#about)
- [Create](#create)
- [New](#new)
- [NewIfNotExists](#newifnotexists)
- [CheckSchema](#checkschema)
- [Exists](#exists)
- [HasColumn](#hascolumn)
- [Drop](#drop)
- [DropIfExists](#dropifexists)
- [Rename](#rename)
- [Query builder](#query-builder)
  - [Select](#select)
  - [Insert](#insert)
  - [Update](#update)
  - [Delete](#delete)

### About

[TSQLite3Table](https://github.com/isemenkov/libpassqlite/blob/master/source/sqlite3/sqlite3.table.pas) class encapsulates the SQLite3 database table.

```pascal
uses
  sqlite3.table;
  
type
  TSQLite3Table = class
```



### Create

A new database table can be created by call its constructor.

```pascal
constructor Create (AErrorsStack : PSQL3LiteErrorsStack; ADBHandle : 
  ppsqlite3; ATableName : String);
```

###### Example

```pascal
uses
  libpassqlite, sqlite3.errors_stack, sqlite3.connection, sqlite3.table;
  
var
  errors : TSQLite3ErrorsStack;
  handle : psqlite3;
  connection : TSQLite3DatabaseConnection;
  table : TSQLite3Table;
  
begin
  errors := TSQLite3ErrorsStack.Create;
  connection := TSQLite3DatabaseConnection.Create(@errors, @handle, 'database', 
    [SQLITE_OPEN_CREATE, SQLITE_OPEN_READWRITE]);
  table := TSQLite3Table.Create(@errors, @handle, 'table_name');
  
  FreeAndNil(connection);
  FreeAndNil(errors); 
end;
```

Or use [TSQLite3Builder](https://github.com/isemenkov/libpassqlite/wiki/TSQLite3Builder) object.

```pascal
function Table (ATableName : String) : TSQLite3Table;
```

###### Example

```pascal
uses
  sqlite3.builder, sqlite3.table;
  
var
  builder : TSQLite3Builder;
  table : TSQLite3Table;
  
begin
  builder := TSQLite3Builder.Create('database', [SQLITE_OPEN_CREATE, SQLITE_OPEN_READWRITE]);
  table := builder.Table('table_name');
  
  FreeAndNil(builder);
end;
```



### New

Create new table from [TSQLite3Schema](https://github.com/isemenkov/libpassqlite/wiki/TSQLite3Schema) object.

```pascal
procedure New (ASchema : TSQLite3Schema);
```

###### Example

```pascal
uses
  sqlite3.builder, sqlite3.schema;
  
var
  builder : TSQLite3Builder;
  schema : TSQLite3Schema;
  
begin
  builder := TSQLite3Builder.Create('database', [SQLITE_OPEN_CREATE, SQLITE_OPEN_READWRITE]);
  schema := TSQLite3Schema;
  schema.Id.Text('value');
  
  builder.Table('table_name').New(schema);
  
  FreeAndNil(builder);
end;
```



### NewIfNotExists

Create new table if it not exists from [TSQLite3Schema](https://github.com/isemenkov/libpassqlite/wiki/TSQLite3Schema) object.

```pascal
procedure NewIfNotExists (ASchema : TSQLite3Schema);
```

###### Example

```pascal
uses
  sqlite3.builder, sqlite3.schema;
  
var
  builder : TSQLite3Builder;
  schema : TSQLite3Schema;
  
begin
  builder := TSQLite3Builder.Create('database', [SQLITE_OPEN_CREATE, SQLITE_OPEN_READWRITE]);
  schema := TSQLite3Schema;
  schema.Id.Text('value');
  
  builder.Table('table_name').NewIfNotExists(schema);
  
  FreeAndNil(builder);
end;
```



### CheckSchema

Check database table schema.

```pascal
function CheckSchema (ASchema : TSQLite3Schema) : Boolean; 
```

###### Example

```pascal
uses
  sqlite3.builder, sqlite3.schema;
  
var
  builder : TSQLite3Builder;
  schema : TSQLite3Schema;
  
begin
  builder := TSQLite3Builder.Create('database', [SQLITE_OPEN_CREATE, SQLITE_OPEN_READWRITE]);
  schema := TSQLite3Schema;
  schema.Id.Text('value');
  
  builder.Table('table_name').NewIfNotExists(schema);
  
  if builder.Table('table_name').CheckSchema(schema) then
    ;
  
  FreeAndNil(builder);
end;
```



### Exists

Check if table exists.

```pascal
function Exists : Boolean;
```

###### Example

```pascal
uses
  sqlite3.builder;
  
var
  builder : TSQLite3Builder;
  
begin
  builder := TSQLite3Builder.Create('database', [SQLITE_OPEN_CREATE, SQLITE_OPEN_READWRITE]);
  
  if builder.Table('table_name').Exists then
    ;
  
  FreeAndNil(builder);
end;
```



### HasColumn

Check if table has column.

```pascal
function HasColumn (AColumnName : String) : Boolean;
```

###### Example

```pascal
uses
  sqlite3.builder;
  
var
  builder : TSQLite3Builder;
  
begin
  builder := TSQLite3Builder.Create('database', [SQLITE_OPEN_CREATE, SQLITE_OPEN_READWRITE]);
    
  if builder.Table('table_name').HasColumn('value') then
    ;
  
  FreeAndNil(builder);
end;
```



### Drop

Delete table.

```pascal
procedure Drop;
```

###### Example

```pascal
uses
  sqlite3.builder;
  
var
  builder : TSQLite3Builder;
  
begin
  builder := TSQLite3Builder.Create('database', [SQLITE_OPEN_CREATE, SQLITE_OPEN_READWRITE]);
  builder.Table('table_name').Drop;
  
  FreeAndNil(builder);
end;
```



### DropIfExists

Delete table if it exists.

```pascal
procedure DropIfExists;
```

###### Example

```pascal
uses
  sqlite3.builder;
  
var
  builder : TSQLite3Builder;
  
begin
  builder := TSQLite3Builder.Create('database', [SQLITE_OPEN_CREATE, SQLITE_OPEN_READWRITE]);
  builder.Table('table_name').DropIfExists;
  
  FreeAndNil(builder);
end;
```



### Rename

Rename table.

```pascal
procedure Rename (ANewName : String);
```

###### Example

```pascal
uses
  sqlite3.builder;
  
var
  builder : TSQLite3Builder;
  
begin
  builder := TSQLite3Builder.Create('database', [SQLITE_OPEN_CREATE, SQLITE_OPEN_READWRITE]);
  builder.Table('table_name').Rename('new_name');
  
  FreeAndNil(builder);
end;
```



### Query builder

#### Select

Create new [TSQLite3Select](https://github.com/isemenkov/libpassqlite/wiki/TSQLite3Select) object for table.

```pascal
function Select : TSQLite3Select;
```

###### Example

```pascal
uses
  sqlite3.builder, sqlite3.select;
  
var
  builder : TSQLite3Builder;
  select : TSQLite3Select;
  
begin
  builder := TSQLite3Builder.Create('database', [SQLITE_OPEN_CREATE, SQLITE_OPEN_READWRITE]);
  select := builder.Table('table_name').Select;
  
  FreeAndNil(builder);
end;
```

#### Insert

Create new [TSQLite3Insert](https://github.com/isemenkov/libpassqlite/wiki/TSQLite3Insert) object for table.

```pascal
function Insert : TSQLite3Insert;
```

###### Example

```pascal
uses
  sqlite3.builder, sqlite3.insert;
  
var
  builder : TSQLite3Builder;
  insert : TSQLite3Insert;
  
begin
  builder := TSQLite3Builder.Create('database', [SQLITE_OPEN_CREATE, SQLITE_OPEN_READWRITE]);
  insert := builder.Table('table_name').Insert;
  
  FreeAndNil(builder);
end;
```

#### Update

Create new [TSQLite3Update](https://github.com/isemenkov/libpassqlite/wiki/TSQLite3Update) object for table.

```pascal
function Update : TSQLite3Update;
```

###### Example

```pascal
uses
  sqlite3.builder, sqlite3.update;
  
var
  builder : TSQLite3Builder;
  update : TSQLite3Update;
  
begin
  builder := TSQLite3Builder.Create('database', [SQLITE_OPEN_CREATE, SQLITE_OPEN_READWRITE]);
  update := builder.Table('table_name').Update;
  
  FreeAndNil(builder);
end;
```

#### Delete

Create new [TSQLite3Delete](https://github.com/isemenkov/libpassqlite/wiki/TSQLite3Delete) object for table.

```pascal
function Delete : TSQLite3Delete;
```

###### Example

```pascal
uses
  sqlite3.builder, sqlite3.delete;
  
var
  builder : TSQLite3Builder;
  delete : TSQLite3Delete;
  
begin
  builder := TSQLite3Builder.Create('database', [SQLITE_OPEN_CREATE, SQLITE_OPEN_READWRITE]);
  delete := builder.Table('table_name').Delete;
  
  FreeAndNil(builder);
end;
```

