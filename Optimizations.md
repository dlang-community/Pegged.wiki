Optimizations
=============

Big subject...


I won't write here about **Pegged** internal optimizations since, as of this writing, there aren't many of them. **Pegged** simplify sequences and choices when they are one element or are sequences of sequences or choices or choices. That's about it.

The thematic of this page is more 'how can I make my grammar faster?'.


First, if you're satisfied with the way a grammar is, you can compile it and drop the resulting code into a file, to make it an independent module. Use `asModule(string moduleName, string grammar)` for that. That'll create a D module that imports `pegged.peg` and contains your grammar. I might add an `asAutonomousModule` function that'd also write the necessary **Pegged** infrastructure in the file, thus making it totally autonomous (you wouldn't need **Pegged** to use it elsewhere).

Once written in a file, the grammar-compiling step can be avoided. It won't make the grammar any faster but does prevent recompiling many times something that is stable.

Second, note there is a tension between a very complete grammar (and hence, parse tree) and a fast one: parsing speed depends (at least) on the grammar depth, its number of rules. So inlining could maybe be used to accelerate somewhat the parsing:

```d
// From
mixin
```


----------

[[Pegged Tutorial]]

[[Pegged]]