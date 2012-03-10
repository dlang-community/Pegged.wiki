Compile-Time Parsing
====================

So, now, what are the advantages of compile-time parsing? The main one as far as I'm concerned is that the parse tree can be used to produce D code at compile-time. If you do not know about **Pegged** parse trees, see [[Parse Trees]].

Once you have a parse tree, it's easy to iterate on the tree, generating D code (as strings) as you go, and assembling them at the end.

Let's use the JSON grammar as an example:

```d
mixin(grammar(`
    JSON   <- :'{' (Pair (:',' Pair)*)? :'}'
    Pair   <- String :':' Value
    Array  <- :'[' (Value (:',' Value)* )? :']'
    Value  <- String 
            / Number 
            / JSON 
            / Array 
            / True 
            / False 
            / Null
    True   <- "true"
    False  <- "false"
    Null   <- "null"
    String <~ :DoubleQuote>Char*>:DoubleQuote
    Char   <~ BackSlash>DoubleQuote 
            / BackSlash>BackSlash 
            / BackSlash>[bfnrt] 
            / BackSlash>'u'>Hex>Hex>Hex>Hex
            / (!DoubleQuote>.)
    Number <~ '0'
            / [1-9]>Digit*>('.'>Digit*)
    Digit  <- [0-9]
    Hex    <- [0-9A-Fa-f]
`));
```

If you do not know what's with the strange squiggly arrow `<~` and the `>` or `:` operators, see [[Extended PEG]]. The summary is that they are there to modify the parse tree when it's being created. You can see them as shortcuts for predefined [[Semantic Actions]].

When parsing a JSON file, this grammar will generate a parse tree whose nodes will have for names "Pair" or "Value" or "String", all the possible rules in this grammar. Let's use this to create a D function that takes a `ParseTree` as input and produce a `string` representing D code storing the parsed JSON object.


