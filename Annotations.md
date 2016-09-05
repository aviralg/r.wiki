## What are annotations?

Annotations are syntactic metadata. They provide information that is not part of the program itself. They have no direct effect on the operation of the code they annotate.

## Specifying annotations:

There are two ways to specify annotations. The second form is a superset of the first form. Since its delimited, it can accept a greater variety of annotations without confusing the parser.

### 1. `@:<annotation>`

This form is restricted. So far, it can only accept datatypes. 

#### Grammar

    <annotation> ::= <datatype>

    <datatype> ::= <atomictype>
                 | <compositetype>            
                 | '(' <atomictype> ')'
                 | '(' <compositetype> ')'
                 | <unittype>

    <atomictype> ::= SYMBOL

    <compositetype> ::= <arraytype>
                      | <listtype>
                      | <functiontype>
                      | <uniontype>

    <arraytype ::= <datatype> '[' <sublist> ']'

    <listtype> ::= '{' <datatypelist> '}'

    <functiontype> ::= '(' <datatypelist> ')' "=>" <datatype>
                     | datatype "=>" datatype

    <unittype> ::= '(' ')'

    <uniontype> ::= <datatype> '|' <datatype>

    <datatypelist> ::= <datatype>
                     | <annotated_symbol>
                     | <datatypelist> ',' <datatype>
                     | <datatypelist> ',' <annotated_symbol>

#### Examples

     - x @:num <- 34

     - x @:char[23] = character(23)

     - x @:(int | char | float) <- 56.0

     - x @:() => () = function() { }

     - x @:{num[10], float[10]} = list(numeric(10), character(10))
     
### 2. `@| <annotation> |@`

This form is quite general. It can accept both datatypes and arbitrary R expressions.

#### Grammar

    <annotation> ::= <datatype>  #described above
                   | <expr_or_assign>  #arbitrary R expression or assignment statement.

#### Examples

     - x @| num |@ <- 34

     - x @| char[23] |@ = character(23)

     - x @| int | char | float |@ <- 56.0

     - x @| () => () |@ = function() { }

     - x @| {num[10], float[10]} |@ = list(numeric(10), character(10))

     - x @| 1 + foo(a, b) |@ <- 89

## References
- https://docs.oracle.com/javase/tutorial/java/annotations/