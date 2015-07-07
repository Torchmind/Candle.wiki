This page documents the Candle file format specification in version **1.0.0 Alpha 1**. If you are searching for a newer specification please refer to the [Specification](Specification) page.

# Keywords
The following keywords have been reserved to ensure current elements and future additions are protected against accidental use by the lexer:

Keyword  | Intended Purpose
-------- | -----------------------------------------
0x       | Hexadecimal integer prefix
copy     | Reserved for future use
false    | Boolean value 0
include  | Reserved for future use
null     | Definition of empty (but existing) values
object   | Reserved for future use
property | Reserved for future use
true     | Boolean value 1
try      | Reserved for future use

Furthermore the following characters are reserved to be used within the syntax only (quoted values are special cased and thus may contain these characters):

Character | Name      | Intended Purpose
--------- | --------- | -----------------------
{ }       | Brace     | Object body declaration
[ ]       | Bracket   | Array content declaration
:         | Colon     | Reserved for future use
,         | Comma     | Array Separator
.         | Dot       | Floating point separator
=         | Equals    | Property assignment
;         | Semicolon | Reserved for future use

# Node Types
The following types are available or reserved for future use:

Type     | Intended Purpose
-------- | ----------------
comment  | Configuration documentation
include  | Reserved for future use
object   | Container for property definitions
property | Key-Value assignment

# Value Types
The following value types are available within property assignments:

Type    | Example            | Intended Purpose
------- | ------------------ | -------------------------------------------------
array   | ```[21, 42]```     | Listing of multiple elements of the **same** type
boolean | ```true```         | Boolean values (true or false)
enum    | ```THE_ANSWER```   | Choice of pre-defined values (see Java Enums)
float   | ```3.14```         | Floating point integers
integer | ```42```           | Integers
null    | ```null```         | Empty node (undefined type)
string  | ```"The answer"``` | Strings

## Array
Arrays may contain any type of value type. If an array does not contain any value it's value type is assumed to be ```null```. An array may additionally contain any number of ```null```-Elements regardless of it's outer type.

## Boolean
Booleans may either have the value ```true``` or ```false```. ```null``` values are interpreted as ```false``` when accessed from the API.

## Enum
Enums are defined by **unquoted** values that follow the [identifier specification](#Identifiers).

## Float
Floating point numbers are declared based on the [Java specification](http://docs.oracle.com/javase/specs/jls/se7/html/jls-4.html#jls-4.2.3) for floating point numbers. The bounds of these floating point numbers may be defined by the implementation. Floating point values may also be expressed using the scientific notation (for example: ```3.30e23```).

## Null
Null values express the existence of a node (and thus shall not cause implementations like the object mapper to re-define their values with default assignments when saving) but an empty value. The implementation is allowed to specify whether a null value is valid in the specific context it is used in.

## String
Strings are quoted values that **may include newlines** and any other character that can be expressed with the chosen file encoding.