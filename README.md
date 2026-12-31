# bloodbigint

[![Written in Blood](https://raw.githubusercontent.com/build-on-blood/brand-kit/main/bob-brand-kit/badges/written-in-blood.svg)](https://github.com/build-on-blood/awesome-blood)

Arbitrary-precision signed integers in pure Blood. Exact for any size — no overflow,
no floats, no FFI.

Magnitude is base 2^32 little-endian limbs with a separate sign; division is binary
long division (simple and always correct); decimal I/O goes through 10^9 chunks.

## API

```blood
let a = bloodbigint.BigInt.from_str("123456789012345678901234567890")?
let b = bloodbigint.BigInt.from_i64(97)

a.add(b)            // BigInt
a.sub(b)            // BigInt
a.mul(b)            // BigInt
a.divmod(b)?        // DivMod { q, r }  — truncates toward zero, r has a's sign
a.pow(64)           // BigInt (0 gives 1)
a.gcd(b)            // BigInt, non-negative
a.cmp(b)            // -1 / 0 / 1
a.negate()          // BigInt
a.is_zero()         // bool
a.to_str()          // decimal string, leading '-' when negative
BigInt.from_u64(42) // from u64
BigInt.zero()       // 0
```

- `from_str(s) fails { BigError }` — optional leading `-`, then decimal digits only
- `divmod(a, b) fails { BigError }` — `DivideByZero` when `b` is 0
- `BigError`: `DivideByZero`, `BadDigit`, `Empty`

## Example

```blood
let f = bloodbigint.BigInt.from_i64(1)
for i in 1..101u64 { f = f.mul(bloodbigint.BigInt.from_u64(i)) }
f.to_str()   // "93326215443944152681699238856266700490715968264381621468592963895217599993229915608941463976156518286253697920827223758251185210916864000000000000000000000000" (158 digits)
```

## Commands

```sh
blood check
blood test --engine vm
```

9 tests, all against Python-computed ground truth: from_str/to_str round trip
(positive, negative, zero, "-0"), powers (2^64, 2^256, (−13)^5, x^0), 100! to all
158 digits, 30-digit × 30-digit product, 10^30 + 1, negative subtraction,
100! divmod 97 (q and r), 2^256 divmod (2^128 + 1), negative truncating division,
gcd (signed), comparisons, and error cases (bad digit, empty, "-", divide by zero).

## Layout

- `bigint.blood` — limb helpers, magnitude arithmetic, division, public API
- `tests.blood`, `main.blood`

## Not yet

- Bitwise operators, shifts by arbitrary counts, modpow (needed for RSA), string-radix
  conversion other than 10, `sqrt`.

## License

MIT
