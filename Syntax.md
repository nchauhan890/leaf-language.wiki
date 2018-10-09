# Syntax

This section describes the syntax rules for Leaf

#### Numbers

The syntax for numbers only accepts integers, and numbers with a deciaml point.
Possible number forms:

`123`

`12.3`

`123.`

`123.0`

#### Strings

Strings are enclosed in single quotes (`''`) and single quotes may not be escaped, however,
newline characters may be used with `\n`. A newline character can be escaped by using a
double backslash `\\n`
Examples of strings:

`'Hello world!'`

`'First line\nSecond line'`

`'First line\\nStill on the first line'`

#### Lists

Lists are denoted by square brackets, which may contain a number of expressions which are
separated by commas:

`[1, 2, 3, 4, 5]`

`[String, 1 + 1, true]`

#### Assignments

Assignments use the assignment operator `<<` and support multiple assignments:

`str << 'hello world'`

`str, decimal, int << 'leaf', 4.53, 86`

In a multiple assignment, there must be the same number of target names as objects
(Note that this isn't always true when unpacking iterable objects).

### Function calls

Function calls use the function name followed by an opening square bracket, function
arguments, modifiers/flags and a closing square bracket. 

Modifiers begin with a tilde (`~`), the modifier name, an assignment operator and
an expression. Flags begin with a tilde also, but only have the flag name afterwards.
Possible function calls:

`show[1, 2, 3 ~end << '' ~comma_sep]`

`show[]`

`show[1]`

`show[~no_newline]`

`show[~end << 'END']`

#### If statements

If statements use the `if`, `then` and `else` keywords. The expression, denoted by `expr` is
evalutated to its boolean value and the body under each section of the if statement must be
indented with a pipe  (`|`). Possible if statement forms: