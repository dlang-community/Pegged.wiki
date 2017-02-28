Traditional PEG does not support left-recursion in grammars. **Pegged** *does* support all sorts of left-recursion since v0.3.0, so you don't need to worry about it. The remainder of this page will explain what left-recursion is, and how **Pegged** detects and deals with it.

Direct Left-Recursion
---------------------

Suppose we wanted to match strings like `n`, `n+n`, `n+n+n`, etc. with a grammar like
```
      Left:
        S <- E eoi
        E <- E '+n' / 'n'
```
Because the first element of the rule `E` is itself `E`, a naive implementation would construct a parser function that would call itself as the first instruction with the same input, thereby recursing immediately without doing anything and without ever to return, until you run out of stack space and [crash](https://github.com/PhilippeSigaud/Pegged/issues/154).

Just changing the order of options is not an option, because the first option would then always only match the first `n`, and no attempts would be made to match the rest of the input.

Hidden Left-Recursion
---------------------

A more subtle form of the same problem is that the recursive element is hidden behind other elements that can succeed without consuming input, like an optional:
```
        E <- F? E '+n' / 'n'
```
Even though `F` is tried first, `F?` does nothing if `F` doesn't match, and in that case execution proceeds to call `E` on the same input and thereby falls into the same trap.

Hidden left-recursion can even be more obscured. Consider this:
```
        E <- F E '+n' / 'n'
        F <- A B C / D*
```
Because `D*` matches the empty string, `F` succeeds without consuming input, and hides left-recursion in `E`. You can imagine that there is no end to how deep left-recursion can be hidden in your grammar.

Indirect Left-Recursion
-----------------------
We've seen that direct left-recursion happens when `E` calls into itself on the same input. Indirect left-recursion happens when `E` as its first step calls any number of other rules, that at one or more points call back into `E` with the same input. For example:
```
        E <- F '+n' / 'n'
        F <- G H / J
        J <- K / E L
```
This causes this left-recursive cycle: `E <- F <- J <- E` on an input that doesn't match `G H` and `K`.

Interlocking cycles
-------------------
It can yet be more complicated. For inputs like `nlm-n+(aaa)n`, this grammar has several interlocking left-recursive cycles:
```
      Left:
        S <- E eoi
        E <- F 'n' / 'n'
        F <- E '+' I* / G '-'
        G <- H 'm' / E
        H <- G 'l'
        I <- '(' A+ ')'
        A <- 'a'
```
1. `E <- F <- E`
2. `G <- H <- G`
3. `E <- F <- G <- E`

Meaning that there is more than one way to left-recurse at the same input.

Another example: two rules that are mutually left-recursive.
```
      Left:
        M <- L eoi
        L <- P '.x' / 'x'
        P <- P '(n)' / L
```
1. `L <- P <- L`
2. `P <- P`
```

Bounded Left-Recursion
======================

The traditional approach to deal with left-recursion is at the grammar level, by rewriting the rules (without changing the language). This puts a large burden on the grammar writer, changes the structure of the grammar and obscures intentions, changes the parse trees, and changes associativity. I won't go into details here.


