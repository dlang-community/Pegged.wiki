Using a Grammar
===============

To use a grammar in **Pegged**, use the static `.parse` method, present in all parser (in a way, defining that something is a **Pegged** parser):

```d
// Continuing with the previous example:
enum input = [
"01-01-2000 abc 109203 AGT",
"01-01-2000 def 1910 ACGAT AGGGAT CGA",
"01-01-2000 def 18629 ACGTTTT GGGGAT",
"02-01-2000 error 0000"
];

void main()
{
    foreach(entry; input)
        writeln(line.parse(entry));
}
```

`line` is the name of the master parser, the one used to call all other rules in the grammar.

To Be Continued...