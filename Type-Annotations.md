Type annotations are normal annotations. 
The following is a proposed syntax for types.

# 1 Atomic Types

## 1.1 Numeric 

These can be specified as `num` or `numeric`.

### Examples

    - x @:numeric <- 34

    - x @| num |@ <- 45

## 1.2 Integer

These can be specified as `int` or `integer`.

### Examples

    - x @:integer <- 34L

    - x @| int |@ <- 45L

## 1.3 Logical

These can be specified as `bool` or `logical`.

### Examples

    - x @:logical <- TRUE

    - x @| bool |@ <- FALSE

## 1.4 Character

These can be specified as `char` or `character`.

### Examples

    - x @:char <- "character"

    - x @| character |@ <- ""

## 1.5 Complex

These can be specified as `cplx` or `complex`.

### Examples

    - x @:complex <- 1 + 2i

    - x @| cplx |@ <- sqrt(-1 + 0i)

## 1.6 Unit
  This denotes absence of value. It indicates side effects. This has been added for function types.

### Examples

    - x @| () -> () |@ <- function() { }

# 2 Composite Types

## 2.1 Vector

A vector is sequence of values of a specified type and length.

### Examples

    - x @:int[23] <- vector("numeric", 23)

    - x @| bool[4] |@ <- logical(4)

    - x @:character[5] <- vector("character", 5)


## 2.2 Matrix

Matrices are two-dimensional arrays.

### Examples

    - matrix @:num[4, 3] <- array(1:12, 
                                  dim = c(4, 3),
                                  dimnames = list(c("one", "two", "three", "four"),
                                                  c("ein", "zwei", "drei")))

    - id3 @:numeric[3, 3] <- diag(3)

## 2.3 Array

Arrays hold multidimensional rectangular data. “Rectangular” means that each row is the same length, and likewise for each column and other dimensions.

### Examples

    - three_d_array @| num[4, 3, 2] |@ <- array(1:24,
                                                dim = c(4, 3, 2),
                                                dimnames = list(c("one", "two", "three", "four"),
                                                                c("ein", "zwei", "drei"),
                                                                c("un", "deux")))

## 2.4 List

A list is a generic vector containing other objects.

### Examples

    - x@| {num[3], char[5], bool[5], int[1]} |@ <- list(c(2, 3, 5), 
                                                        c("aa", "bb", "cc", "dd", "ee"), 
                                                        c(TRUE, FALSE, TRUE, FALSE, FALSE), 
                                                        3)

## 2.5 Data Frame

A data frame is a list of vectors of equal length.

### Examples

    - df @| [num[3], char[3], bool[3]] |@  <- data.frame(c(2, 3, 5), 
                                                         c("aa", "bb", "cc"), 
                                                         c(TRUE, FALSE, TRUE)) 

## 2.6 Union Types

A union type represents a set of permitted types

### Examples

    - x @| int | char |@ <- 34
      x <- "union type"

## 2.7 Function Type

A function type specifies the input and output type of functions

### Examples:

    - f1 @| (int, numeric) => num |@ <- function(x, y) { 
                                            x + y 
                                        }

    - f2 @| void => int |@ <- function() { 
                                  1L 
                              }

    - f3 @| (numeric | logical, int) => num |@ <- function(x, y) { 
                                                      x + y 
                                                  }

    - f4 @| int => (int => int) |@ <- function(x) {
                                          function(y) {
                                              x + y
                                          }
                                       }


# References
- http://www.r-tutor.com/r-introduction/list
- http://www.r-tutor.com/r-introduction/basic-data-types/complex
- http://www.r-tutor.com/r-introduction/data-frame
- https://www.r-bloggers.com/how-do-i-create-the-identity-matrix-in-r/
- https://www.safaribooksonline.com/library/view/learning-r/9781449357160/ch04.html