<!-- SPDX-License-Identifier: LGPL-3.0-only -->
<!-- SPDX-FileCopyrightText: Copyright (C) 2026 mplx <mplx@jennifer-lang.dev> -->

# Availability

`status(c)` reads VIES's REST availability endpoint, `STATUS_ENDPOINT`,
once (no retries): whether the service itself is up, and for each member
state the word VIES uses (`Available` or `Unavailable` seen live; any
other is kept too). `available` is true only for `Available`;
`availability` keeps the word as sent.

```jennifer
def s as vies.Status init vies.status(vies.client());
for (def cs in $s.countries) {
    if (not $cs.available) {
        io.printf("%s is %s\n", $cs.country, $cs.availability);
    }
}
```

The endpoint is not under the SOAP endpoint's path, so `withEndpoint` does
not move it; `withStatusEndpoint(c, url)` does, under the same rule
(`https://`, or `http://` on this machine). An HTTP failure is a
`ViesError` with code `""` and its status (`transient` for 503), as is an
answer that is not the expected JSON; a reply over 64 KiB is kind
`"limit"`, a server that does not answer in time `"timeout"`, one that
cannot be reached a `net.NetError` (kind `"net"`).

## The test service

`sandboxClient()` talks to the Commission's test service, which answers by
number: `100` is valid, `200` invalid, and `201` to `601` each return
one fault (`300` `SERVICE_UNAVAILABLE`, `600` `MS_MAX_CONCURRENT_REQ`,
...). Syntax checks and retries are off on it. It is not named
`testClient()` because the test runner would take that exported name for a
test.
