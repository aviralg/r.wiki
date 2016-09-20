Annotations can be useful for the following applications.

### 1. Warnings

Annotations can be used by library writers to signal warnings if certain deprecated API is used.

``` R
f @:deprecated <- function(w)  { 
    // do something with w
}
```

Now whenever `f` is used, a deprecated warning can be raised.
It can also be used to suppress warnings in a function -

``` R
f <- function(w) @:suppress_warning("<warning_type>")  { 
    // do something with w
}
```

### 2. Compiler Magic

Annotations can be used to specify certain flags to the compiler -

We could tell the compiler to do tail call elimination using an attribute -

``` R
f <- function(w) @:tailrec  { 
    // do something with w
}
```

Or, we could tell the compiler to inline any use of a function -

``` R
f @:inline <- function(w) { 
    // do something with w
}
```

### 3. Logging

Logging values which describe the state of the program can be used for performance and correctness monitoring.


``` R
x = some_arbitrary_computation()
log(x, level="debug")
```

could be expressed as -

``` R
x @:log("debug") <- some_arbitrary_computation()
```

and


``` R
ans <- withCallingHandler(log(-1), warning = function(w) { print(w); })
```

can be expressed as -


``` R
ans <- @:handler(warning = print) log(-1)
```

### 4. Testing

Annotations can be a good way of specifying test cases for function.

Example -

``` R

f <- function(i1, i2) {
    // some computation done with i1 and i2
} @:check_eq(10, 12, 34, "<error-statement>") // i1 is 10, i2 is 12 and the result is 34
  @:check_neq(10, 12, 33, "<error-specification>")
  @:check_pred(10, 12, function(result) { result <= 100; }, "<error-specification>")
```

    
### 5. Contracts

Contracts are partial specifications that can be added to program code.

``` R
sqrt <- function(x) {
    if(x >= 0) {
        r <- newton_raphson(x, 1.0);
        if (abs(r * r - x) <= epsilon) {
            r
        } else
        {
            stop("Not precise")
        }
    }
    else {
        stop("Can't compute square root of negative number.")
    }
}
```

can be written as -

``` R
sqrt <- function(x)  @:pre(x >= 0, "Can't compute square root of negative number.") 
{
    newton_raphson(x, 1.0);
} @:post(function(result) 
    { 
        abs(result * result - x) <= epsilon 
    },
    "Not precise")
```

In general,

``` R

f <- function(x, y, z) @:pre(cond1, "<error-1>") 
                       @:pre(cond2, "<error-2>")
                       @:pre(cond3, "<error-3>") 
{
    // some heavy lifting done here
} @:post(cond4, "<error-4>")
  @:post(cond5, "<error-5>")

```

is equivalent to (this translation is not precise) - 

``` R

f <- function(x, y, z) {
    if (!cond1(x, y, z)) { stop("<error-1>") }
    if (!cond2(x, y, z)) { stop("<error-2>") }
    if (!cond3(x, y, z)) { stop("<error-3>") }
    // heavy lifting code copied as it is
    if (!cond4(result)) { stop("<error-4>") }
    if (!cond5(result)) { stop("<error-5>") }
    if (!cond6(result)) { stop("<error-6)") }
}

```

One could easily envision some invariants to be satisfied both at the beginning and end of each iteration for some looping computation. Such a code could be written in usual R as -


``` R
for(<looping-criteria>)
{
    if(!<invariant-1> || !<invariant-2> || !<invariant-3>)
    {
        break;
    }
    <statements>
    if(!<invariant-1> || !<invariant-2> || !<invariant-3>)
    {
        break;
    }
}

```

With the use of annotations, one can write this as -

``` R

for(<looping-criteria>) @:invariant(<invariant-1>)
                        @:invariant(<invariant-2>)
                        @:invariant(<invariant-3>)
{
    
    <statements>
}

```

Similarly, repeat loops can be succinctly expressed as -

``` R
repeat @:invariant(<some_condition_here>)
{
    // body
}

```

### 6. Loops - A pretty syntax for `break` and `next`

`break` and `next` are used in `for`, `while` and `repeat` to break out of the loop or to move to the next iteration, respectively.
Using annotations, these can be expressed succinctly. This introduces no new semantical difference but makes the syntax less verbose and more expressive.

##### `for`
The default `for` loop has the syntax -
```R
for(<looping-criteria>)
{
    <statements>
    if (<break-condition-1> || <break-condition-2>)
    {
        break;
    }
    <statements>
    if (<next-condition>)
    {
        next;
    }
    <statements>
}
```

With annotations, one can change this to -

```R
for(<looping-criteria>)
{
    <statements>
    @:break(<break-condition-1>)
    @:break(<break-condition-2>)
    <statements>
    @:next(<next-condition>)
    <statements>
}
```

##### `while`
The default `while` loop has the syntax -
```R
while(<logical-condition>)
{
    <statements>
    if (<next-condition>)
    {
        next;
    }
    <statements>
}
```

With annotations, one can change this to -

```R
while(<logical-condition>)
{
    <statements>
    @:next(<next-condition>)
    <statements>
}
```

##### `repeat`

The `repeat` loop has the syntax -

```R
repeat
{
    if (<break-condition-1>)
    {
        break;
    }
    <statements>
    if (<next-condition>)
    {
        next;
    }
    <statements>
    if (<break-condition-2>)
    {
        break;
    }
    <statements>
}
```

With annotations, one can change this to -

```R
repeat
{
    @:break(<break-condition-1>)
    <statements>
    @:next(<next-condition>)
    <statements>
    @:break(<break-condition-2>)
    <statements>
}
```

One can envision numerous other extensions to the `repeat` loop -

```R

repeat @:unless(<some_condition_here>) 
{
    // repeat while the condition is false
}

repeat @:when(<some_condition_here>)
{
    // repeat while the condition is true
}

```

### 7. Parallelism

An interesting use of annotations is in specifying computations that can run in parallel. Example -

If the iterations of this loop are independent of each other, one could annotate the loop and tell a library to generate code to execute the iterations in parallel.

``` R
for (i in seq) :@parallelize
{
    <some-compuations>
}
```

Another interesting use could be to specify async computations.

``` R
x <- @:async { t1 <- computation_1();
               t2 <- computation_2(); 
             }
```

This is of course very crude and syntactically not valid, but one could think of using promises/futures to express async computations using this annotation mechanism as a library extension.

### References

1. [Contracts for Scala](http://link.springer.com/chapter/10.1007/978-3-642-16612-9_5)
2. [PAL: Exploiting Java Annotations for Parallelism](http://link.springer.com/chapter/10.1007%2F978-0-387-72812-4_7)
3. [Software Manipulation with Annotations in Java](http://link.springer.com/chapter/10.1007/978-3-540-89762-0_6)
4. [A Refactoring Library for Scala Compiler Extensions](http://link.springer.com/chapter/10.1007/978-3-662-46663-6_2)
5. [JUMP-From Java Annotations to UML Profiles](http://link.springer.com/chapter/10.1007/978-3-319-11653-2_34)
6. [Annotations-Scala Documentation](http://docs.scala-lang.org/tutorials/tour/annotations.html)
7. [Annotations-Java Documentation](https://docs.oracle.com/javase/tutorial/java/annotations/index.html)
8. [Testing-Pyret Documentation](https://www.pyret.org/docs/latest/testing.html)
9. [Programming in Scala-Annotations](http://www.artima.com/pins1ed/annotations.html)