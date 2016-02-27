**(Under construction)**

Sometimes it is difficult to see why your grammar fails to parse a certain input, and you would wish to see inside what's going on. Pegged allows you to do just that after enabling the built-in tracer. Beware that tracing can produce a lot of output, especially with large grammars, so read on to learn about conditional tracing. Try not to trace non-memoizing parsers, as it is little practical to analyse gigabytes of tracing. In other words: don't trace compile-time generated parsers because they don't support memorisation, generate the [[parser as a module|Grammars-as-D-Modules]] instead.

The tracer is implemented in `peg.d`, under the `version (tracer)` conditional. So to enable the tracer it is important that `peg.d` is included in the compilation and that `-version="tracer"` is given as compile option.

Tracing can be switched on and off dynamically, either by calling the global switches `traceAll()` and `traceNothing()`, or by registering a trace condition method. The default is `traceNothing()`. Using `traceAll()` will cause every rule to be traced, also the built-in Pegged rules. And should you trace a compile-time generated parser, Pegged itself is also traced while it parses your grammar. To restrict tracing to the rules generated from `MyGrammar`, you can set a trace conditional using a lambda like
```d
version (tracer)
{
    setTraceConditionFunction(ruleName => ruleName.startsWith("MyGrammar"));
}
```
If you need to analyse a more elaborate parse and want to only start tracing when `RuleOfInterest` is tried, you can use the following condition function:
```d
version (tracer)
{
    bool cond(string ruleName)
    {
        static startTrace = false;
        if (ruleName.startsWith("MyGrammar.RuleOfInterest"))
            startTrace = true;
        return startTrace && ruleName.startsWith("MyGrammar");
    }
    setTraceConditionFunction(&cond);
}
```
