PEG Basics
==========

Parsing Expressions Grammars (PEG) are a recent addition to the grammar and parsing world. They were proposed by Bryan Ford in 2004 (see [Wikipedia](http://en.wikipedia.org/wiki/Parsing_expression_grammar).

Mostly, they describe a way to _read_ inputs and destructure them into rules instead of explaining how to produce strings, as other grammars do. Bryan Ford created them with programming languages in mind and, as such, they are well suited to describe computer/machine grammars (DSL, JSON, the D grammar, even the PEG grammar itself).

Terminals:
----------

Using the PEG formalism, the terminals (parsing expressions that do not depend on other expressions) are:

- 'xxxx' or "xxxx", that matches literals. For example, '(' matches one opening parenthesis (no more, no less, no other character). "abc" matches the string "abc", " " matches one space, and so on. If the input characters are not those waited for, the expression fails and does not consume any input. You can use 'xxxx' or "xxxx" interchangeably for any character or string, though it's more common to use ' with lone characters and " for strings. 

- . (dot) is an expression matching any character. It does _not_ match the empty string.

Non Terminals:
--------------

Given `a`, `b`, `c`, ... as parsing expressions, you can combine them using operators:

- `a b` (with spaces between them) is the 'sequence' expression, matching `a` (consuming input characters in the process) and then `b`. It succeeds if `a` and `b` succeed, and fails if any of them fails. A major difference between PEG and other grammar formalisms (like regexen) is that there is no backtracking in PEGs. If `b` fails, the entire expression fails, even if `a` could offer different matches.

- That means that "abc" "def" is equivalent to "abcdef". That's a point were **Pegged** slightly diverges from standard PEG: **Pegged** grammars are space-insensitive by default (that may change): they consume blank chars (spaces, tabs, line terminators) between any sequence members. There is a way to get the standard PEG way, see other parts of this tutorial.

- Of course, sequences can have as many elements as you wish: `a b c b a a` is a perfectly valid sequence.

- `a / b` is the 'ordered choice' expression: it tries to match `a`. If `a` matches, it succeeds and consumes the elements needed by `a`. If `a` fails, it tries `b`. In any case (success or failure), it returns `b`'s parsing result. It's 'ordered' in that it always tests sub-expressions in the order they were given. So `a / b / c` will _always_ test first for `a`, then `b` and lastly `c`. That also means that in `a / b / a`, the second `a` is useless: it will be tested with exactly the same input than the first and will fail as well. This ordering make PEG non-ambiguous. A PEG _never_ gives rise to an ambiguous grammar, as can be the case with other formalisms.

- Choice has a lower priority than sequence, so `a b / c` is `(a b) / c`. As is commonly the case, parenthesis (`( )`) can be used to group expressions together. So If you meant '`a` and then `b` or `c`', use `a (b / c)`.

- PEG uses the three regex-standard postfix operators `?` (option, aka zero-or-one), `*` (aka Kleene star, zero-or-more) and `+` (one-or-more). They act on the preceding expression: `a?` will match 0 or 1 `a`, `"abc"*` zero-or-more "abc", and `(a b)+` will match one or more `(a b)` sequence. In PEG these operators are greedy: they consume as many input characters as they can. That means that `a* a` will always fail: as long as there is something an `a` can consume, the `*` operator will make it so. Once there is no input, the `a*` transmits the input to the second sequence member, which, being also an `a`, will fail. As previously seen, this is not strictly true in **Pegged**, as any blank character between the two sequence members will be consumed by the grammar. So, in **Pegged**, `a* a*` will match "aaaa    aaaaaaaaa".

- PEG uses predicates, expressions that succeed or fail but do not consume any input. `&` is the positive lookahead predicate: `&a` succeeds if `a` succeeds and fails if `a` fails. `!a` is the negative lookahead predicate: it succeeds when `a` fails and inversely, never consuming any input. So `!'_' .` is a parsing expression that matches any char but the underscore ('_'). Let's explain this: if the first char is an underscore, `!'_'` fails and the entire `!'_' .` sequence fails, not consuming any input. If the first char is not an underscore, `!'_'` succeeds and the sequence tests its second member, namely `.` that matches any char, thus succeeding globally.

- 