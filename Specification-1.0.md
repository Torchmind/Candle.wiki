This page documents the Candle file format specification of version **1.0**. If you are searching for a newer specification please refer to the [Specification](Specification) page.

# Keywords

| Keyword       | Purpose                                                                              | Notes |
| ------------- | ------------------------------------------------------------------------------------ | ----- |
| `default`     | Refers to the respective default value of a given property                         |       |
| `false`       |                                                                                    |       |
| `include`     | Instructs the parser to embed the contents of another file at the current location | Unsupported when decoding streams |
| `try_include` | Sames as include without hard failure conditions                                   | Unsupported when decoding streams |
| `null`        | Logically equal to a null pointer (e.g. not set)                                   |       |
| `true`        |                                                                                    |       |

# Tokens

| Token | Purpose                                             | Notes |
| ----- | --------------------------------------------------- | ----- |
| `{`   | Introduces a new block of properties                |       |
| `}`   | Signifies the end of a block                        |       |
| `[`   | Introduces a new array of arbitrary length and type |       |
| `]`   | Signifies the end of an array                       |       |
| `//`  | Line Comment                                        |       |
| `/*`  | Introduces a comment block                          |       |
| `*/`  | Signifies the end of a comment block                |       |
| `"`   | Introduces or signifies the end of a string literal |       |
| `,`   | Array element separator                             |       |
| `.`   | Floating point separator                            |       |
| `=`   | Property assignment operator                        |       |
| `;`   | Alternative to line feed                            |       |
| `0x`  | Hexadecimal value marker                            |       |
| `+`   | Addition operator                                   |       |
| `-`   | Subtraction operator                                |       |
| `*`   | Multiplication operator                             |       |
| `/`   | Division operator                                   |       |
| `%`   | Percentage marker                                   |       |

# Scalars

| Type    | Description                    | Notation     | Notes                                              |
| ------- | ------------------------------ | ------------ | -------------------------------------------------- |
| array   | A list of scalar values        | `[0, 1]`     |                                                    |
| boolean |                                | `true`       | `null` converts to false in mapper                 |
| enum    | A named value of a limited set | `THE_ANSWER` | May be unsupported due to lacking language support |
| float   | Floating point value           | `42.05`      | `null` converts to zero in mapper                  |
| integer | Numeric value                  | `42`         | `null` converts to zero in mapper                  |
| string  |                                | `I am bread` |                                                    |

# Escape Sequences

| Sequence | Description                  | Notes |
| -------- | ---------------------------- | ----- |
| `\n`     | Newline Character            |       |
| `\r`     | Carriage Return Character    |       |
| `\t`     | Horizontal Tab Character     |       |
| `\uXXXX` | Unicode Character            |       |

# Structure

Objects may be nested near infinitely (where the limit depends on memory availability and the desired object format). Each respective object within the tree may contain exactly one instance of a given property. If multiple values are present, the last value within the file shall override any previous definitions.

Inclusions behave exactly as if the contents of the included file was present at the location of the include (e.g. similarly to pre-processor definitions).

Semicolons are entirely optional and may be used to specify multiple properties on a single line if desired. Omitted properties are considered equal to null (or the respective equivalent for the target type).

```candle
propertyA = "valueA"

propertyB {
  propertyA = "valueA"
  
  propertyB {
    propertyA = "valueA"

    propertyB { ... }
  }
}
```
