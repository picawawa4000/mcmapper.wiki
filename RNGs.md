Vanilla Minecraft has two major RNGs: the legacy Java random, which this library calls `CheckedRandom`, and the new `XoroshiroRandom`. These two RNGs both inherit from the same `Random` interface, so they can be used interchangeably as type `Random&`. (Do not use simply `Random`; that will not compile.)

`Random` specifies the following pure virtual functions:

* `next_i32(i32 bound)`: Returns a signed 32-bit integer in the range [0, bound - 1].
* `next_f32()`: Returns a single-precision float in the range [0, 1].
* `next_f64()`: Returns a double-precision float in the range [0, 1].
* `next_i64()`: Returns a signed 64-bit integer. Currently unimplemented for `XoroshiroRandom` (which has a `next_u64`), so avoid it where possible.
* `next_bool()`: Returns a boolean (either `true` or `false`).
* `setSeed(u64 seed)`: Changes the internal state (seed) of the generator.
* `skip(i32 count)`: Skips `count` calls, whatever that might mean for the generator.

`XoroshiroRandom` and `CheckedRandom` each additionally have their own `next` functions, with different signatures:

* `XoroshiroRandom`'s `next` function has the signature `u64 next_u64()`, which advances the internal state once.
* `CheckedRandom`'s `next` function has the signature `i32 next(i32 bits)`, which advances the internal state once, regardless of the value of `bits`, which is only used to format the output.

It is advised to avoid using generic `Random&` types when you know what kind of generator will be passed in. Use `XoroshiroRandom&` or `CheckedRandom&` instead, where possible.

All of these are defined in the header `<mcmapper/rng/rng.hpp>`, which additionally includes a function `split` for splitting `XoroshiroRandom`s (that is, converting a pre-existing `XoroshiroRandom` into a new `XoroshiroRandom` based on a block position, as well as the internal state of that `XoroshiroRandom`) and a function `isSlimeChunk` for determining whether a given chunk is a slime chunk.

For those who are technically inclined (and because this documentation does not seem to exist anywhere else), the advancement functions for each of the generators are as follows (these are copy-pasted from the aforementioned file):

* `CheckedRandom`: 
```C++
this->seed = (this->seed * 0x5deece66d + 11) & ((1ULL << 48) - 1);
return (i32)(this->seed >> (48 - bits));
```
* `XoroshiroRandom`:
```C++
u64 lo = this->lo;
u64 hi = this->hi;
u64 ret = rol(lo + hi, 17) + lo;
hi ^= lo;
this->lo = rol(lo, 49) ^ hi ^ (hi << 21);
this->hi = rol(hi, 28);
return ret;
```

`CheckedRandom` was the only RNG in Vanilla Minecraft all the way up until 1.18, when `XoroshiroRandom` was introduced. As a side note, `CheckedRandom` has been "cracked"; that is, it is possible to find an initial seed value that can output any sequence of integers, if such a sequence can be output by the generator at all. Cracking `XoroshiroRandom` is still an open problem.