# protobuf

Protocol Buffers' wire format (a writer and a reader, no `.proto` compiler) for [Quarz](https://quarz.dev). Being built; see [quarz-lang/otel#20](https://github.com/quarz-lang/otel/issues/20) for the design.

Written in Quarz over its standard library only:

- `Protobuf::Writer` writes fields by their numbers. A nested message is written as its tag and its size, then its fields: `w.message(field, size) { … }` takes the size, which `Protobuf::Size` computes, and refuses a block that writes another number of bytes.
- `Protobuf::Reader` reads them back, one field at a time, skipping unknown ones. The input is the network's, so lengths, varints and nesting are checked before any work, and a refusal is a `Protobuf::DecodeError` naming the byte offset, never the bytes.
- There is no `.proto` parser, no code generation, no reflection and no JSON mapping.
- `double` and `float` are a `Float`'s IEEE 754 bits (binary64; binary32 rounded to nearest, ties to even), with NaN payloads and `-0.0` kept.

```quarz
w = Protobuf::Writer.new
w.varint(1, 150)
w.message(3, Protobuf::Size.string(1, "testing")) { w.string(1, "testing") }
w.to_bytes.hex   # => "0896011a090a0774657374696e67"
```
