Behind the Curtain: How Pegged Works
====================================

Plumbing
--------

Basically, **Pegged** constructs [expression templates](http://www10.informatik.uni-erlangen.de/~pflaum/pflaum/ProSeminar/exprtmpl.html) to associate parsers together according to PEG rules. That is to say, `a b / c` is rewritten as `Or!(Seq!(a,b), c)`. By the way, you _can_ assemble **Pegged**  parsers in this way, if you want to. Just import `pegged.peg` (where they are defined) and play. No need for the `pegged.grammar` module. This is what most C++ PEG library do: they give you a  collection of parsers which you can link together to construct complicated expressions.

I did the same for types once, see [this module](http://svn.dsource.org/projects/dranges/trunk/dranges/docs/typepattern.html). The power is the same than for **Pegged**, it's just expression rapidly become unreadable:

```d
(a b c / (d !e f))+
```

compared to:

```d
OneOrMore!( Or!( Seq!(a,b,c), Seq!(d, NegLookAhead!(e), f)))
```

And still, due to D nice template syntax and tuple template parameters, I can assure you it's _far_ nicer than the equivalent C++ code. But you can understand how it may be difficult for someone else to 'parse' (pun intended) your code afterwards. Have a look at `pegged.peg`, where pre-defined combinations are. 

Anyway, back to **Pegged** proper.

Parser
------

All **Pegged** predefined parsers or parser combinators defined in the `pegged.peg` module are classes that inherit from the `Parser` class. To make a class a **Pegged** parser, derive it from `Parser` and use a static `.parse` method. See [[User-Defined Parsers]] for a more in-depth look at this.

A grammar rule is a class that inherits from the parsing expression on the arrow's right. So `"Rule <- A B / C"` becomes:

```d
class Rule : Or!(Seq!(A,B), C) { ... }
```

This is where it becomes interesting. Why did I chose classes as the basic building block in **Pegged**: to allow recursive rules. With structs I can do:

```d
alias  Or!(Seq!(A,B), C) Rule;
```

But not:

```d
// "Parens <- '(' Parens ')' / Identifier"
alias Or!(Seq!(Lit!("("), Parens, Lit!(")")), Identifier) Parens; // bzzzt!
```

Because in the alias expression, `Parens` is not yet defined and the compiler rightfully complains. But with classes, we can use the [curiouslt recursive template pattern](http://en.wikipedia.org/wiki/Curiously_recurring_template_pattern), which was seen in C++ but works perfectly in D:

```d
class Parens : Or!(Seq!(Lit!("("), Parens, Lit!(")")), Identifier)
{ ... }
```

Yes, that works. (*shameless plug: I wrote a big tutorial on templates, it's another Gtihub project of mine you can find [here](https://github.com/PhilippeSigaud/D-templates-tutorial), just select the pdf).


