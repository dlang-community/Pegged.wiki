Parametrized Rules
==================

**Pegged** piggybacks on D nice template syntax to get parametrized rules: rules that take other parsing expressions as arguments. The syntax is quite simple:

```
List(Elem, Sep) <- Elem (Sep Elem)*
```

Which, as you might gather, means `List(Elem, Sep)` is a parser recognizing an `Elem` possibly followed by more `Sep`-separated `Elem`s.

To use a parametrized rule, invoke it with parsing expressions:

```
ArgList <- '(' List(Identifier, ',') ')'
```

So, an `ArgList` is a comma-separated list of identifiers enclosed between parenthesis. **Pegged** is smart enough to produce the correct code for argument parsing expressions, which can be as complicated as you want (any parsing expression will do).

That means any repetitive pattern you see in your grammar can be extracted and abstracted away as a parametrized rule. For example, it's common in PEG to see:

```
Rule <~ (!Expr .)*
```

Which means 'any char, as long as it's not an `Expr`. To get text up to an end-of-line marker, for example:

```
Line <~ (!EOL .)* (EOL / EOI)
```

(`EOL` and `EOI` are [[Predefined Parsers]]).

Let's call this pattern AllUntil:

```
AllUntil(Pred) <~ (!Pred .)*
```

This can be generalized further:

```
Until(Expr, Pred) <- (!Pred Expr)*
AllUntil(Pred)    <~ Until(., Pred)
```

**Pegged** parsers are classes (see [[Behind the Curtain: How Pegged Works]]). As you may gather, parametrized rules are just class templates:

```d
class Until(Expr, Pred) : ZeroOrMore!(Seq!(NegLookAhead!(Pred), Expr)) { ... }
```

Which means they can be directly invoked by the user, like this:

```d
auto p = AllUntil!(EOL).parse("Hello
World");

assert(p.capture[0] == "Hello");
```


* * * *

Next Lesson: [[Named Captures]]


* * * *

[[Pegged Tutorial]]