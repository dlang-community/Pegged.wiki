Grammar Examples
================

To show how to create a grammar and to see what **Pegged** can manager, I added a `/examples/` directory containing, as of this writing, the following grammars.

Simple grammars:
----------------

These grammars have about a dozen rules (say, from 5 to 20 rules):

* [arithmetic.d](https://github.com/PhilippeSigaud/Pegged/blob/master/pegged/examples/arithmetic.d)

* [numbers.d](https://github.com/PhilippeSigaud/Pegged/blob/master/pegged/examples/numbers.d)

* [csv.d](https://github.com/PhilippeSigaud/Pegged/blob/master/pegged/examples/csv.d)

* [json.d](https://github.com/PhilippeSigaud/Pegged/blob/master/pegged/examples/json.d)

Medium-size Grammars:
---------------------

About 20 - 100 rules:

* [markdown.d](https://github.com/PhilippeSigaud/Pegged/blob/master/pegged/examples/markdown.d)

* [oberon2.d](https://github.com/PhilippeSigaud/Pegged/blob/master/pegged/examples/oberon2.d)

* [xml.d](https://github.com/PhilippeSigaud/Pegged/blob/master/pegged/examples/xml.d)

* [constraints.d](https://github.com/PhilippeSigaud/Pegged/blob/master/pegged/examples/constraints.d)

Large grammars:
---------------

I'll call *large* grammars that have hundreds of rules:

* [dgrammar.d](https://github.com/PhilippeSigaud/Pegged/blob/master/pegged/examples/dgrammar.d)


To Be Added:
------------

* A C grammar. The ISO standard gives one.

* A more complete XML grammar (the standard grammar is an 80-rules medium-size grammar)

* The Javascript grammar, probably (I'm not so sure about

* `printf`/`writef` format grammar: a nice example of a small DSL.
