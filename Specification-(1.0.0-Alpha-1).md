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