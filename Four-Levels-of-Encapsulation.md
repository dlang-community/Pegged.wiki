The Four Levels of Encapsulation
================================

OK, this is *not* implemented right now.

I want to let a grammar define encapsulation (for want of a better word). Let me explain:

- Level 0 is 'freeform': a grammar is an anonymous list of rules dropped where they are mixed in. The rules do not know one another. There is no parse tree simplification.
- Level 1 is 'open': a grammar is anonymous, but the rules know one another: they treat sister rules as important enough to be kept in a parse tree. Parse trees coming from rules outside the grammar can be cut, only their captures are interesting and kept. This is what **Pegged** does right now. I should probably explain that in more detail somewhere. External rules can refer to the grammar rules by their names.
- Level 2 is 'closed': a grammar is a parser in its own right, the rules are defined inside this parser. External rules calls from inside the grammar are cut (like level 1). External rules can only refer to the grammar rules by their qualified names: `grammar.rule`. Even though you can do that, it's slightly discouraged: the grammar is in effect more closed than the previous level.
- Level 3 is 'sealed': the rules are a private part of the grammar. External rules *cannot* access the inner rules. Only the grammar itself can be used for a `.parse()` call.

For levels 2 and 3, a grammar must have a name.

Possible syntax:

```d
mixin(grammar("
  MyGrammar1(closed)
    Rule1 <- ...
    Rule2 <- ...
"));

mixin(grammar("
  MyGrammar2(sealed)
    Rule3 <- ...
    Rule4 <- ...
"));

enum p1 = MyGrammar1.parse(input); // OK, equivalent to the following:
enum p2 = MyGrammar1.Rule1.parse(input); // OK
enum p3 = Rule1.parse(input); // NOK!

enum p4 = MyGrammar2.parse(input); // OK, the only call possible for a sealed grammar
enum p5 = MyGrammar2.Rule3.parse(input); // NOK!
```

* * * *

Next lesson: [[Behind the Curtain: How Pegged Works]]

* * * *

[[Pegged Tutorial]]