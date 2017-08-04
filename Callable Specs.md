We've talked about how we can validate data with [[predicates|Predicates]], use
those predicates to validate [[collections|Collection Specs]], build
[[conditional specs|Conditional Specs]], and store those specs in a [[global
registry|Registry]].

The next thing on our list of things to validate is callables: Procs, Methods
and any object that responds to `#call`. The tool for this job is [`S.fspec`][fspec].

`fspec` can take an `:args` spec, `:ret` spec and `:fn` spec.

## :args

## :ret

## :fn

[fspec]: http://www.rubydoc.info/github/english/speculation/master/Speculation#fspec-class_method
