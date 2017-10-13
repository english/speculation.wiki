We've talked about how we can validate data with [[predicates|Predicates]], use
those predicates to validate [[collections|Collection Specs]], build
[[conditional specs|Conditional Specs]], and store those specs in a [[global
registry|Registry]].

Next on our list of things to validate is callables: Procs, Methods
and any object that responds to `#call`. The tool for this job is [`S.fspec`][fspec].

What does it mean for a Proc (or any other callable) to be valid? A valid Proc
should take a set of describable values as arguments, and given those arguments
return a describable value. Speculation achieves this by generating arguments
(based off the given `:args` spec), calling the Proc, and then validating the
return value.

`fspec` can take an `:args` spec, `:block` spec, `:ret` spec, and `:fn` spec.

## :args

This spec will validate the arguments - provided as an array - to the callable.
Any spec would work here, however a regex spec will likely be the most
appropriate.

## :block

A spec, likely another callable spec, that describes the block (a `Proc` or
`nil`) that the callable should expect.

## :ret

Here, we spec the return value of the callable. Any spec is fine to use.

## :fn

Sometimes there may be a relationship between a callable's arguments and return
value. This relationship may be impossible to describe in a traditional static
typing system, however, since we're able to utilize the features of our
programming language to specify properties, we can achieve this quite easily.
All we need to do is to write a spec that accepts a `Hash` with the following
keys:

- `:args` - an array of the arguments provided to the callable
- `:block` - the block provided as a `Proc` (or `nil` if none were provided) to the callable
- `:ret` - the value returned after invoking the callable

## Examples

```ruby
no_arg_callable = ->() { }
one_arg_callable = ->(x) { }

class TwoArgsCallable
  def call(a, b)
    a + b
  end
end

S.valid? S.fspec(:args => S.cat), no_arg_callable  # => true
S.valid? S.fspec(:args => S.cat), one_arg_callable # => false

S.valid? S.fspec(:args => S.cat(:a => Integer)), no_arg_callable  # => false
S.valid? S.fspec(:args => S.cat(:a => Integer)), one_arg_callable # => true
S.valid? S.fspec(:args => S.cat(:a => String)), one_arg_callable  # => true

spec = S.fspec(:args => S.cat(:first_arg => String, :second_arg => String), :ret => String)
S.valid? spec, TwoArgsCallable.new # => true

spec = S.fspec(:args => S.cat(:a => String, :b => String),
               :ret => String,
               :fn => ->(fn) { fn[:args][:a].length + fn[:args][:b].length == fn[:ret].length })

S.valid? spec, TwoArgsCallable.new # => true
```

---

## fdef

Usually you will want to define a spec for a callable *and* register that spec
in the global registry.

`fdef`

[fspec]: http://www.rubydoc.info/github/english/speculation/master/Speculation#fspec-class_method
