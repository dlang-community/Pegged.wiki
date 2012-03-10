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



Next lesson [[Generating Code]]


* * * *

[[Pegged Tutorial]]