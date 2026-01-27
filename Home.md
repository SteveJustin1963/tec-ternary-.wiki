 ## SQL is a database structural query language 
that uses ternary logic to handle comparisons with NULL field content. NULL represents missing data in a database and SQL uses a fragment of Kleene K3 logic with AND, OR, and NOT tables to interpret UNKNOWN as an intermediate value. However, some set operations like UNION or INTERSECT treat NULLs as equal, which critics argue deprives SQL of intuitive semantics. The SQL standard includes an optional feature called F571, which adds unary operators like IS UNKNOWN to make the SQL three-valued logic functionally complete, allowing its logical operators to express any three-valued logical function.



## ref1. For the ternary mechanics to work in FORTH language, we go first create the word n>tfl:
```
\ convert decimal value to ternary flag 
: n>tfl ( n --- tfl) 
    dup  0= if            \ test if n equal 0 
        drop 0 
    else 
        dup  1 and 0> if  \ test if n is ODD 
            drop 1 
        else 
            drop 2        \ else n is EVEN 
        then 
    then 
  ;
``` 
The Forth code shown defines the word n>tfl, which is a function that takes a decimal integer n as input and returns a ternary flag tfl. A ternary flag can have one of three possible values: 0, 1, or 2.

The function n>tfl works by first checking if the input value n is equal to zero. If n is zero, then the output tfl is also zero. If n is not zero, then the function checks whether n is odd or even using the bitwise operator and. If n is odd, then tfl is set to 1. Otherwise, if n is even, then tfl is set to 2.

The purpose of this function is to convert decimal integers to ternary flags, which can be used to represent the three possible states of ternary logic: true, false, or unknown. Once we have defined n>tfl, we can use it to implement the ternary logic operators AND, OR, NOT, XOR, and NAND in Forth.

## Ref
- https://en.wikipedia.org/wiki/Three-valued_logic
- https://arduino-forth.com/article/FORTH_exemples_ternaryLogic --1
- https://www.youtube.com/watch?v=R4achTEgXEw&ab_channel=Codeolences
