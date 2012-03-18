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

Documentation
-------------

- Explain how to change the **Pegged** grammar

- Explain the D grammar

- Explain how to do compile-time parsing and tree-walking

- Example on how to generate code/string
