**Parameter types**, or just types, are the different classes of values that Dragonsbreath can understand as parameters to commands. If you're not sure what parameters are, see the wiki homepage for a syntax breakdown.

There are two classes of types - primitive types, which contain a single value like a string or number, and *composite* types, which are types that contain other types. Remember how on the wiki homepage I said that DSL like `if it is FEMALE`, actually *doesn't* break the language's syntax rules of `[command] [parameters...]` - the reason is that the text `it is FEMALE` is actually a single composite type - the `eq` type! Inside, it contains the values for both sides of the comparison.

Types are listed in order of priority, from highest to lowest. For example, `it` is a valid token, but because of its higher priority, it registers as `{ type: 'it' }`, not as `{ type: 'token' }`.

## Primitive Types

### `it`
> **Example:** it

The keyword `it` is a special type in Dragonsbreath. When converted to Pokeemerald, `it` immediately becomes `VAR_RESULT`. Use of `it` allows you to write English-like conditions like `if it is 1`.

### `number`
> **Examples:** 1, 3.1415

A number refers to a an integer or floating point number that is not inside quotes. It is unchanged when converted to Pokeemerald.

### `string`
> **Example:** "hello world"

A string is a block of text wrapped in quotes. Currently only double quotes are supported.

### `constant`
> **Examples:** FEMALE, A_SCREAMING_SNAKE

A constant is an all-uppercase string with no spaces that is not inside quotes. These are frequently used in Pokeemerald to represent preprocessor constants, and so are built into Dragonsbreath as a special type.

### `token`
> **Examples:** hello, hello_world

A token is a string with no spaces that is not inside quotes. These are uncommon, but are used in cases such as the `script` command: there must be one, and only one parameter, and it must be a token.

## Composite Types

### `eq`
> **Examples:** it is FEMALE, 1 eq 2

`eq` represents an equality check. It is written as two primitive types, separated by either `==`, `===`, `is`, or `eq`. All of those options are identical and exist to provide more options for natural syntax. I recommend going with whatever makes any given part of a script read most naturally.

### `lt`
> **Example:** 4 < 5

`lt` represents a less-than check. It is written as two primitive types, separated by either `<`, or `lt`.

### `gt`
> **Example:** 5 > 4

`gt` represents a greater-than check. It is written as two primitive types, separated by their `>`, or `gt`. 

### `le`
> **Example:** 4 <= 4

`le` represents a less-than-or-equals check. It is written as two primitive types, separated by their `<=`, or `le`. 

### `ge`
> **Example:** 5 >= 5

`ge` represents a greater-than-or-equals check. It is written as two primitive types, separated by their `>=`, or `ge`. 