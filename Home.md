## SQL is a database structural query language 
that uses ternary logic to handle comparisons with NULL field content. NULL represents missing data in a database and SQL uses a fragment of Kleene K3 logic with AND, OR, and NOT tables to interpret UNKNOWN as an intermediate value. However, some set operations like UNION or INTERSECT treat NULLs as equal, which critics argue deprives SQL of intuitive semantics. The SQL standard includes an optional feature called F571, which adds unary operators like IS UNKNOWN to make the SQL three-valued logic functionally complete, allowing its logical operators to express any three-valued logical function.

## Ref
- https://en.wikipedia.org/wiki/Three-valued_logic
- https://arduino-forth.com/article/FORTH_exemples_ternaryLogic

