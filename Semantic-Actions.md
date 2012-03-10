Semantic Actions
================

Syntax
------

Semantic actions are introduced with the `{ActionName}` syntax, just behind the expression you want to give an action. When the expression returns from parsing, `ActionNamed` is called on the expression `Output`. An action can be any callable, as long as it has a name, accepts an `Output` as argument and returns an `Output`.

```
Rule1 <- Expr1 Expr2 {ActionA} Expr3 {ActionB)
Rule2 <- (Expr1 / Expr2) {ActionA} Expr3
Rule3 <{ActionB} Expr2 / Expr 3 (!Expr1 Expr2)*
Rule4 <- (Expr1 {ActionA} Expr2 {ActionB}) {ActionC}
```

The previous example demonstrates some ways an action can be declared: 

* for `Rule1`, `ActionA` is called once `Expr2` finish parsing and then `ActionB` for `Expr3`.

* for `Rule2`, `ActionA` is called once the 'or' expression returns, be it with an `Expr1` or an `Expr2`. `Expr3` has no associated action.

* `Rule3` is an example of rule-level action: once the right-hand side expression returns, `ActionB` is called on its output.

* `Rule4` is an example of nested actions: `ActionA` is called after `Expr1`, `ActionB` after `Expr2` and than `ActionC` on the global sequence output.


What Can Be Done With Semantic Actions
--------------------------------------

What are actions good for? They offer the user a window during the parsing process. Since they are passed the complete output of an expression, they can modify the output, or construct some value based on the passed argument. Let's demonstrate the two uses:

```d
Output cutChildren(Output o)
{
    o.children == null;
    return o;
}
```

`cutChildren` is an parse-tree-pruning action: it just nullify the `children` array in the output's parse tree. Put it after expressions where you don't care for children expressions and just want to keep the captures.

```d
Output first(Output o)
{
    if (o.capture.length > 1)
        o.capture.length = 1;
    return o;
}
```

Expression-Level or Rule-Level Actions?
---------------------------------------

There is no real difference between

```
Rule1 <- Expr1 {Action}
```

and 

```
Rule1 <{Action} Expr1
```

But there *is* a difference between

```
Rule1 <-  A {ActionA} B {ActionB}
Rule2 <-  B A
A <- ...
B <- ...
```

and

```
Rule1 <-  A B
Rule2 <-  B A
A <{ActionA} ...
B <{ActionB} ...
```

The latter means that `ActionA` gets called *every time* `A` is used, in `Rule1` as well as in `Rule2`. Whereas for the former grammar the actions are activated only for `Rule1`. Just decide what you want for your grammar.



Possible Extensions
-------------------

I'm playing with the following ideas concerning actions:

* Permitting different names in a `{ }` block, like this: `{ActionA, ActionB}`. That would mean: call `ActionA` on the parsing expression result, then `ActionB` on `ActionA` return.

* Permitting other arguments, like this: `{dropChild(1)}`, which would call `dropChild(ruleOutput, 1)`. Heck, in DMD 2.059 with UFCS enabled, it's just `ruleOutput.dropChild(1)` which is *quite* easy to code.

* Defining some standard actions. The drop (`:`) and fuse (`~`) operators should be accessible as actions and also other basic tree operations.

Next lesson [[Generating Code]]


* * * *

[[Pegged Tutorial]]