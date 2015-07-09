This page documents the Candle file format specification in version **1.0.0 Alpha 1**. If you are searching for a newer specification please refer to the [Specification](Specification) page.

# Keywords
The following keywords have been reserved to ensure current elements and future additions are protected against accidental use by the lexer:

Keyword  | Intended Purpose
-------- | --------------------------------------------------
0x       | Hexadecimal integer prefix
copy     | Reserved for future use
default  | Definition of the default (version specific) value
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

# Comments
Comments may either be single-lined (using ```//``` as a prefix) or multi-lined (using ```/*``` for opening and ```*/``` for ending the comment. They may appear wherever an assignment or object expression may be positioned (thus they may **not** appear within arrays but **may** appear on the same line as another statement).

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
Arrays may contain any type of value type except another array. If an array does not contain any value it's value type is assumed to be ```null```. An array may additionally contain any number of ```null```-Elements regardless of it's outer type
Note: Arrays may contain an extra comma (",") at the end of their value list.

## Boolean
Booleans may either have the value ```true``` or ```false```. ```null``` values are interpreted as ```false``` when accessed from the API.

## Enum
Enums are defined by **unquoted** values that follow the [identifier specification](#Identifiers). Additionally enum values *must be* exclusively UPPERCASE.

## Float
Floating point numbers are declared based on the [Java specification](http://docs.oracle.com/javase/specs/jls/se7/html/jls-4.html#jls-4.2.3) for floating point numbers. The bounds of these floating point numbers may be defined by the implementation. Floating point values may also be expressed using the scientific notation (for example: ```3.30e23```).

## Null
Null values express the existence of a node (and thus shall not cause implementations like the object mapper to re-define their values with default assignments when saving) but an empty value. The implementation is allowed to specify whether a null value is valid in the specific context it is used in.

## String
Strings are quoted values that **may include newlines** and any other character that can be expressed with the chosen file encoding. To reduce problems caused by special characters in some encodings Candle also supports the following escape sequences:

Sequence      | Purpose
------------- | -------
\b            | Backspace Control Character
\f            | Form Feed Control Character
\n            | Newline
\r            | Carriage Return
\t            | Horizontal Tab
\u[0-9A-F]{4} | Unicode Character

# Additional notes
* Defining a value twice in the same context shall overwrite the previously known value

# Example File containing all elements
```candle
/*
 * Copyright 2015 Johannes Donath <johannesd@torchmind.com>
 * and other copyright owners as documented in the project's IP log.
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obtain a copy of the License at
 *
 * 	http://www.apache.org/licenses/LICENSE-2.0
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * limitations under the License.
 */
property1 = "Test"
property2 = "Test\"Test"
property3 = "Test\\Test"
property4 = "Test\bTest"
property5 = "Test\fTest"
property6 = "Test\nTest"
property7 = "Test\rTest"
property8 = "Test\tTest"
property9 = "Test\u2764Test"
property10 = 1234
property11 = -1234
property12 = 0xFF
property13 = 1.23
property14 = -1.23
property15 = true
property16 = false
property17 = VALUE1
property18 = ["Test 1", "Test 2", "Test 3"]
property19 = [1, 2, 3, 4]
property20 = [-1, -2, -3, -4]
property21 = [0xA, 0xB, 0xC, 0xD]
property22 = [1.1, 1.2, 1.3, 1.4]
property23 = [true, false, true, false]
property24 = [VALUE1, VALUE2, VALUE3, VALUE4]
property25 = [
        "Test 1",
        "Test 2",
        "Test 3",
        "Test 4"
]

// Test Comment
object1 {
        property1 = "Test"
        property2 = "Test\"Test"
        property3 = "Test\\Test"
        property4 = "Test\bTest"
        property5 = "Test\fTest"
        property6 = "Test\nTest"
        property7 = "Test\rTest"
        property8 = "Test\tTest"
        property9 = "Test\u2764Test"
        property10 = 1234
        property11 = -1234
        property12 = 0xFF
        property13 = 1.23
        property14 = -1.23
        property15 = true
        property16 = false
        property17 = VALUE1
        property18 = ["Test 1", "Test 2", "Test 3"]
        property19 = [1, 2, 3, 4]
        property20 = [-1, -2, -3, -4]
        property21 = [0xA, 0xB, 0xC, 0xD]
        property22 = [1.1, 1.2, 1.3, 1.4]
        property23 = [true, false, true, false]
        property24 = [VALUE1, VALUE2, VALUE3, VALUE4]
        property25 = [
                "Test 1",
                "Test 2",
                "Test 3",
                "Test 4"
        ]

        child1 {
                property1 = "Test"
                property2 = "Test\"Test"
                property3 = "Test\\Test"
                property4 = "Test\bTest"
                property5 = "Test\fTest"
                property6 = "Test\nTest"
                property7 = "Test\rTest"
                property8 = "Test\tTest"
                property9 = "Test\u2764Test"
                property10 = 1234
                property11 = -1234
                property12 = 0xFF
                property13 = 1.23
                property14 = -1.23
                property15 = true
                property16 = false
                property17 = VALUE1
                property18 = ["Test 1", "Test 2", "Test 3"]
                property19 = [1, 2, 3, 4]
                property20 = [-1, -2, -3, -4]
                property21 = [0xA, 0xB, 0xC, 0xD]
                property22 = [1.1, 1.2, 1.3, 1.4]
                property23 = [true, false, true, false]
                property24 = [VALUE1, VALUE2, VALUE3, VALUE4]
                property25 = [
                        "Test 1",
                        "Test 2",
                        "Test 3",
                        "Test 4"
                ]

                child1 {
                        property1 = "Test"
                        property2 = "Test\"Test"
                        property3 = "Test\\Test"
                        property4 = "Test\bTest"
                        property5 = "Test\fTest"
                        property6 = "Test\nTest"
                        property7 = "Test\rTest"
                        property8 = "Test\tTest"
                        property9 = "Test\u2764Test"
                        property10 = 1234
                        property11 = -1234
                        property12 = 0xFF
                        property13 = 1.23
                        property14 = -1.23
                        property15 = true
                        property16 = false
                        property17 = VALUE1
                        property18 = ["Test 1", "Test 2", "Test 3"]
                        property19 = [1, 2, 3, 4]
                        property20 = [-1, -2, -3, -4]
                        property21 = [0xA, 0xB, 0xC, 0xD]
                        property22 = [1.1, 1.2, 1.3, 1.4]
                        property23 = [true, false, true, false]
                        property24 = [VALUE1, VALUE2, VALUE3, VALUE4]
                        property25 = [
                                "Test 1",
                                "Test 2",
                                "Test 3",
                                "Test 4"
                        ]
                }
        }

        child2 {
                property1 = "Test"
                property2 = "Test\"Test"
                property3 = "Test\\Test"
                property4 = "Test\bTest"
                property5 = "Test\fTest"
                property6 = "Test\nTest"
                property7 = "Test\rTest"
                property8 = "Test\tTest"
                property9 = "Test\u2764Test"
                property10 = 1234
                property11 = -1234
                property12 = 0xFF
                property13 = 1.23
                property14 = -1.23
                property15 = true
                property16 = false
                property17 = VALUE1
                property18 = ["Test 1", "Test 2", "Test 3"]
                property19 = [1, 2, 3, 4]
                property20 = [-1, -2, -3, -4]
                property21 = [0xA, 0xB, 0xC, 0xD]
                property22 = [1.1, 1.2, 1.3, 1.4]
                property23 = [true, false, true, false]
                property24 = [VALUE1, VALUE2, VALUE3, VALUE4]
                property25 = [
                        "Test 1",
                        "Test 2",
                        "Test 3",
                        "Test 4"
                ]
        }
}
```