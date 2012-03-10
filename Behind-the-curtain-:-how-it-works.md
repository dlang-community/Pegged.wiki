Behind the Curtain: How Pegged Works
====================================

Plumbing
--------

Basically, **Pegged** constructs [expression templates](http://www10.informatik.uni-erlangen.de/~pflaum/pflaum/ProSeminar/exprtmpl.html) to associate parsers together according to PEG rules. That is to say, `a b / c` is rewritten as `Or!(Seq!(a,b), c)`. By the way, you _can_ assemble **Pegged** parsers in this way, if you want to. This is what most C++ PEG library do: they give you a  collection of parsers which you can link together to construct complicated expressions.

I did the same for types once, see [this module](http://svn.dsource.org/projects/dranges/trunk/dranges/docs/typepattern.html). The power is the same than for **Pegged**, it's just expression rapidly become undreadable:

```d
(a b c / (d !e f))+
```

compared to:

```d
OneOrMore!(
           Or!(
               Seq!(a,b,c),
               Seq!(d, NegLookAhead!(e), f)
              )
          )
```

And still, due to D nice template syntax and tuple template parameters, I can assure you it's _far_ nicer than the equivalent C++ code.

Anyway, back to **Pegged**proper.

Parser
------

All **Pegged** predefined parsers or parser combinator are classes that inherit from the `Parser` class. To make a class a **Pegged** parser, derive it from `Parser` and use a static `.parse` method. See [[User-Defined Parsers]] for a more in-depth look at this.

In **Pegged** a grammar rule is just a class that inherits from the parsing expression on the arrow's right. So `"Rule <- A B / C"` becomes:

```d
class Rule : Or!(Seq!(A,B), C) { ... }
```