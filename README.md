# ratt_example

A Rattle library for half-open intervals. The lower bound is inclusive and the upper bound is exclusive. Empty and reversed intervals contain no values.

```rust
ratt_example::contains(1, 5, 1) // true
ratt_example::contains(1, 5, 5) // false
```

The contract in [src/lib.rt](src/lib.rt) specifies the result for every unsigned 64-bit input. The [AnTT module](proofs/Lib.antt) selects the proof tactic.

Published package name on a local Ratt registry: `@alexvyber/ratt_example`.

[MIT license](LICENSE)
