### Table of contents

  * [About](#about)
  * [TOptionalValue](#toptionalvalue)
  * [Create](#create)
  * [Push](#push)
  * [Pop](#pop)
  * [Count](#count)
  * [Iterate](#iterate)

### About

TSQLite3ErrorsStack collect database errors.

```pascal
uses
  sqlite3.errors_stack;
  
type
  TSQL3LiteErrorsStack = class({$IFDEF FPC}specialize{$ENDIF}
    TListErrorsStack<String>)
```



### TOptionalValue

If macro `{$USE_OPTIONAL}` is defined, then all methods return a [TOptionalValue](https://github.com/isemenkov/pascalutils/blob/master/source/utils.optional.pas) wrapper, otherwise String. 

```pascal
uses
  utils.optional;

type
  TOptionalValue = {$IFDEF FPC}specialize{$ENDIF} TOptional<String>;
```

For non-existent values, returns a empty TOptionalValue if defined or an EErrorNotExists is thrown.

```pascal
type
  {$IFNDEF USE_OPTIONAL}
  EErrorNotExists = class(Exception);
  {$ENDIF}
```



### Create

A new errors stack can be created by call its constructor.

```pascal
constructor Create;
```

###### Example

```pascal
uses
  utils.errors_stack;

var
  errors : TSQL3LiteErrorsStack;
  
begin
  errors := TSQL3LiteErrorsStack.Create;

  FreeAndNil(errors);
end;
```



### Push

Push error to stack.

```pascal
procedure Push (AError : String);
procedure Push (AError : TSQLite3Code);
procedure Push (AErrorCode : Integer);
```

###### Example

```pascal
uses
  utils.errors_stack;

var
  errors : TSQL3LiteErrorsStack;
  
begin
  errors := TSQL3LiteErrorsStack.Create;
  errors.Push(SQLITE_ERROR);

  FreeAndNil(errors);
end;
```



### Pop

Return top error and remove it from stack. 

```pascal
function Pop : {$IFNDEF USE_OPTIONAL}String{$ELSE}TOptionalError{$ENDIF};
```

If errors stack not contains values then returns empty [TOptionalValue](#toptionalvalue) or raise EErrorNotExists.

###### Example

```pascal
uses
  utils.errors_stack;

var
  errors : TSQL3LiteErrorsStack;
  
begin
  errors := TSQL3LiteErrorsStack.Create;
  writeln(errors.Pop);

  FreeAndNil(errors);
end;
```



### Count

Return stack count elements.

```pascal
function Count : LongInt;
```

###### Example

```pascal
uses
  utils.errors_stack;

var
  errors : TSQL3LiteErrorsStack;
  
begin
  errors := TSQL3LiteErrorsStack.Create;
  writeln(errors.Count);

  FreeAndNil(errors);
end;
```



### Iterate

It is possible to iterate for TSQLite3ErrorsStack values using `in` operator. Each value would present as String.

###### Example

```pascal
uses
  utils.errors_stack;

var
  errors : TSQL3LiteErrorsStack;
  value : String;
  
begin
  errors := TSQL3LiteErrorsStack.Create;
  for value in errors do
    ;

  FreeAndNil(errors);
end;
```

