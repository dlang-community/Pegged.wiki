Parsing error message
===============

To obtains the parsing error message, and not the full tree in **Pegged**, just call `failMsg` property of ParseTree:

```d
import pegged.grammar;
import std.stdio;

mixin(grammar(`
Gram:
    A < (B C :eol? )* :eoi
    B <- 'b'*
    C <- 'c'
`));

auto g =
   "bbbc
   bc
   c
   h
   bbc
   ";
auto parseTree = Gram(g);
writeln(parseTree.failMsg); // Shows: Failure at line 3, col 3, after "c\n   c\n   " expected "end of input", but got "h\n   bbc\n "
```


Customize error message
--------------------

`failMsg` can accept two optional parameters to customize the generated string. The first is a delegate function that allows to customize the fail message. The second is the string returned at success.


```d
import pegged.grammar;
import std.stdio;
import std.conv : to;

mixin(grammar(`
Gram:
    A < (B C :eol? )* :eoi
    B <- 'b'*
    C <- 'c'
`));


auto g =
   "bbbc
   bc
   c
   h
   bbc
   ";
auto parseTree = Gram(g);
string msg = parseTree.failMsg((Position pos, string left, string right, const ParseTree p) => 
      "Failure at line " ~ to!string(pos.line) ~ ", col " ~ to!string(pos.col) ~ "."
      , "Ok!");
writeln(msg); // Now shows : Failure at line 3, col 3.
```

For reference, the default error formatting function it's like this : 

```d
/**
  * Default fail message formating function
  */
auto defaultFormatFailMsg = delegate (Position pos, string left, string right, const ParseTree pt) 
{
    return "Failure at line " ~ to!string(pos.line) ~ ", col " ~ to!string(pos.col) ~ ", "
        ~ (left.length > 0 ? "after " ~ left.stringified ~ " " : "")
        ~ "expected " ~ (pt.matches.length > 0 ? pt.matches[$ - 1].stringified : "NO MATCH")
        ~ `, but got ` ~ right.stringified;
};
```
