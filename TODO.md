TODO
====


New parsers
-----------

- Extracting the useful parsers from `pegged.examples.json` (strings) and `pegged.examples.numbers` (numbers) and put them in a new `pegged.predefined` module.

- Add predefined parametrized rules in `pegged.predefined`: `List(Elem, Sep)`, `But(Pred)`, `Until(Pred)`, `Sequence(Begin, Elem, Sep, End) <- Begin List(!End Elem, Sep) End` and arrays/strings/parenthesis lists. Also comments (line comments and nested comments)

Infrastructure
--------------

- Add a BeginPos and EndPos member to any parse result (line/col)

- Make rule names enumerated results to use `final switch` on them

- Use indices internally

- Autosimplification of the parse tree: for any parse result with only one child, cut one level

- Implement the four levels of encapsulation ([[Four Levels]])

- Grammar optimization: inlining, for example

- parse `wstring`s and `dstring`s

- Add unit-tests. I tend to write docs and unittests as I go, D making that so easy. **Pegged** is an exception, which I'll kill with extreme prejudice.

- Directly reading a grammar from a file.

- A better error reporting would be good. Maybe with threading some error stack.

- Better rules to control the parse tree: right now, the 'fuse' (~) and 'discard' (:) rules are there. Maybe something to tell the grammar to simplify a branch or using a policy for the parse tree construction and the level of simplification before presenting it to the user.

- A way to indicate rule-level space sensitivity.

- Right now, grammars are 'open' in that you cannot defined multiple rules with the same name in the same module. Use D modules to, well, do modularization of your code. But I intend to put different levels of 'openness'. See [[Four Levels of Encapsulation]]. You can use qualified identifiers for the rules names, though.

Documentation
-------------

- Explain how to change the **Pegged** grammar

- Explain the D grammar

- Explain how to do compile-time parsing and tree-walking

- Example on how to generate code/string

