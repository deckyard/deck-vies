<!-- SPDX-License-Identifier: LGPL-3.0-only -->
<!-- SPDX-FileCopyrightText: Copyright (C) 2026 mplx <mplx@jennifer-lang.dev> -->

# Checking a number

```jennifer
def r as vies.Result init vies.check(vies.client(), "IE", "IE 6388047V");
if ($r.valid) {
    io.printf("%s, %s (%s)\n", $r.name, $r.address, $r.requestDate);
}
```

A number VIES does not know is an answer with `valid` false, not an
error. Some member states do not disclose the trader's name or address;
VIES then sends `---`, which the deck turns into `""`. An address often
spans several lines (`"OOSTERDOKSKADE 00163\n1011DL AMSTERDAM"`); the deck
trims its ends only.

`checkApprox` makes the same check and also sends the caller's own VAT
number. Its answer carries a consultation number, `requestIdentifier`:
keep it with the invoice as proof that the number was checked on that
date. An answer without one (missing or empty) is no proof, so it is a
`ViesError` with code `""`, never a result. A check is proof only for its
date, so the deck caches nothing.

Each answer must be the one asked for: a `checkVatResponse` for `check`, a
`checkVatApproxResponse` for `checkApprox` (by local name, any prefix),
echoing the country code and number sent (after normalisation). Anything
else is a `ViesError` with code `""`, not transient, with the reply's HTTP
status.

```jennifer
def p as vies.ApproxResult init vies.checkApprox(vies.client(), "DE", "123456789", "AT", "U12345678");
io.printf("%s %s\n", $p.requestDate, $p.requestIdentifier);
```

## Normalising

`normalize(country, number)` removes spaces, dots and hyphens, upper-cases
the number and drops a leading country prefix; `parse(vat)` splits a
number written with its prefix (`"ATU12345678"`, `"de 123 456 789"`).
VIES's country codes are the member states' ISO codes, except `EL` for
Greece (`GR` is accepted and taken as `EL`), plus `XI` for Northern
Ireland; `countries()` lists them. A number that already fits its country's
syntax keeps its first two characters, so a French number whose key is
`FR` (`"FR123456789"`) is not taken for a prefix.

A Belgian number of 9 digits is the old form of today's 10: the deck adds
the leading `0` after removing separators and the prefix, so
`"BE 417.497.106"` becomes `0417497106`, the number VIES is asked and
echoes. Other lengths are left to the syntax check.

Before any request, `check` refuses a number that does not fit its
country's syntax (`isWellFormed`), so an obviously wrong number fails
offline. The syntax says nothing about a number being registered; check
digits are left to VIES.
