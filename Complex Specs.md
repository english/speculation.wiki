# Complex Specs

While [Predicates](/wiki/Predicates) form the foundation of Speculation, higher order specs allow
describing complex data structures easily.

## coll_of

Homogeneous collections can be spec'd with [`S.coll_of`][coll_of]:

```rb
S.valid? S.coll_of(String), [1, 2, 3]  # => false
S.valid? S.coll_of(Integer), [1, 2, 3] # => true
```

Additional constraints can also be provided:

```rb
spec = S.coll_of(Integer, :min_count => 2, :max_count => 4, :kind => Array, :distinct => true)

S.valid? spec, [1, 2, 3]       # => true
S.valid? spec, [1, 2, 3, 4, 5] # => false
S.valid? spec, [1, 2, 3, 3]    # => false
```

## tuple

[`S.tuple`][tuple] is for collections with (potentially heterogeneous) positional 'fields'.

```rb
S.valid? S.tuple(Integer, Integer), [1, 2]                # => true
S.valid? S.tuple(String, Integer, Float), ["foo", 1, 1.2] # => true
```

## hash_of

[`S.hash_of`][hash_of] describes [Hashes][ruby-hash] with homogeneous key and value predicates:

```rb
S.valid?(S.hash_of(String, String), { "foo" => "bar" }) # => true
S.valid?(S.hash_of(String, String), { "foo" => 1 })     # => false
```

## keys

When working with heterogeneous hashes where keys have special meaning, [S.keys][keys] steps in.
`S.keys` can be given required and optional spec names. When conforming a Hash, presence of required
keys is checked first:

```rb
spec = S.keys(:req => [:"foo/bar"])
S.valid?(spec, { :"foo/bar" => "baz" }) # => true
S.valid?(spec, {})                      # => false
```

Second, each key in the hash is conformed against a registered spec of the same name:

```rb
S.def :"foo/bar", Integer
spec = S.keys(:req => [:"foo/bar"])
S.valid?(spec, { :"foo/bar" => "baz" }) # => false
S.explain(spec, { :"foo/bar" => "baz" })
# => In: [:"foo/bar"] val: "baz" fails spec: :"foo/bar" at: [:"foo/bar"] predicate: [Integer, ["baz"]]
```

`S.keys` will conform a hash's key if a matching one is found in the spec registry even if it isn't
a required key for that spec:

```rb
S.def :"foo/bar", Integer
spec = S.keys
S.valid?(spec, { :"foo/bar" => "baz" }) # => false
S.explain(spec, { :"foo/bar" => "baz" })
# => In: [:"foo/bar"] val: "baz" fails spec: :"foo/bar" at: [:"foo/bar"] predicate: [Integer, ["baz"]]
```

This may seem odd at first. However, the reasoning behind this is to separate the specification of
required keysets and values. See [clojure.spec's rationale][keyset-rationale] for more detail on
this feature.

`S.keys` can conform both [namespaced keys][namespaced symbols] and non-namespaced keys in hashes.
To require a
non-namespaced symbol, use the `:req_un` option.

```rb
spec = S.keys(:req_un => [:"foo/bar"])
S.valid?(spec, { :bar => "baz" })
```

See the [API documentation][keys] for additional arguments.

## every

TODO

## every_kv

TODO

[coll_of]: http://www.rubydoc.info/github/english/speculation/master/Speculation#coll_of-class_method
[tuple]: http://www.rubydoc.info/github/english/speculation/master/Speculation#tuple-class_method
[hash_of]: http://www.rubydoc.info/github/english/speculation/master/Speculation#hash_of-class_method
[keys]: http://www.rubydoc.info/github/english/speculation/master/Speculation#keys-class_method
[ruby-hash]: https://ruby-doc.org/core-2.4.0/Hash.html
[keyset-rationale]: https://clojure.org/about/spec#_map_specs_should_be_of_keysets_only
[namespaced-symbols]: /wiki/Namespaced Symbols
