# STATUS

Last verified: 2026-12-31, Blood 0.0.28, `blood check` clean, `blood test --engine vm` → 9/9 passed.

## Verified
- `from_str` / `to_str` round trip: 30-digit positive, negative, "0", "-0".
- `2^64`, `2^256`, `(-13)^5 = -371293`, `7^0 = 1`.
- `100!` equals the exact 158-digit value (checked against Python).
- 30-digit × 30-digit product, `10^30 + 1`, `5 - 12345678901234567890` negative result.
- `100! divmod 97` quotient and remainder; `2^256 divmod (2^128 + 1)`.
- Negative division truncates toward zero: `-7 / 2 = -3 r -1`, `7 / -2 = -3 r 1`.
- `gcd(1071, 462) = 21`, `gcd(-1071, 462) = 21`; `cmp` across signs and equal values.
- Errors: bad digit, empty string, bare "-", divide by zero.

## Not done yet
- Bitwise ops, arbitrary shifts, modpow, other radices, sqrt.

## Pitfalls found (Blood 0.0.28)
- A helper whose parameter is moved into a result (`into_str`) needs `move b: T` in its
  signature and `move b` at the call site.
- `try { f()? } catch { _ => "ok" }` fails when `f` returns a struct, not a string —
  put the catch in a `-> bool` helper with `return true` in the catch arm instead.
- Locals are mutable without `mut`; `Object { field: ... }` assignment to a local works.
- Loop with `let i = len; loop { if i == 0 { break } i -= 1; ... }` is the idiom for
  counting down without a reverse range.
