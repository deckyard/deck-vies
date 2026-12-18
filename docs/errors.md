<!-- SPDX-License-Identifier: LGPL-3.0-only -->
<!-- SPDX-FileCopyrightText: Copyright (C) 2026 mplx <mplx@jennifer-lang.dev> -->

# Errors and retries

A refused or failed check throws `ViesError` (kind `"vies"`):

| Field | Meaning |
|---|---|
| `code` | VIES's fault code, `""` for an error found locally or a failed HTTP exchange |
| `transient` | "try again later": one of `TRANSIENT_CODES`, or the service's 503 maintenance page |
| `status` | the HTTP status of the reply refused, 0 for a local error |

A server that does not answer in time is kind `"timeout"`, one that closes
the connection under the call kind `"closed"`. A server that cannot be reached
(connection refused or reset, DNS, TLS, a close before any answer) is the
transport's `net.NetError` (kind `"net"`), passed on with its fields:
`reason` says which, `sent` false means VIES never got the request. None of
these is retried.

The fault codes:

| Code | Meaning | Transient |
|---|---|---|
| `INVALID_INPUT` | the country code is unknown or the number empty | no |
| `INVALID_REQUESTER_INFO` | VIES refused the requester's number (`checkApprox`) | no |
| `VAT_BLOCKED`, `IP_BLOCKED` | the number or the caller is blocked | no |
| `SERVICE_UNAVAILABLE` | VIES itself failed | yes |
| `MS_UNAVAILABLE` | the member state's register does not answer | yes |
| `TIMEOUT` | the member state did not answer in time | yes |
| `GLOBAL_MAX_CONCURRENT_REQ`, `MS_MAX_CONCURRENT_REQ` (and `_TIME`) | too many requests, overall or to that member state | yes |

A transient fault, and an HTTP 503 (the service's maintenance or overload
page, `UNAVAILABLE_STATUS`), is retried `DEFAULT_RETRIES` (2) times,
waiting 1 s and then 2 s; `withRetries(c, n, backoffMs)` changes both.
Each wait doubles the one before but never exceeds `MAX_WAIT_MS` (30 s),
so the most retries allowed, 10, wait at most 5 minutes in all. A member
state is often down for maintenance at night: a transient error after the
retries means "check again later", not "the number is wrong". Any other
HTTP failure (500, 502, ...) is final. A reply over 64 KiB
is kind `"limit"`.

```jennifer
try {
    def r as vies.Result init vies.check(vies.client(), "FR", "12345678901");
} catch (e) {
    if ($e.kind == vies.ERROR_KIND and $e.transient) {
        io.printf("VIES is busy, try later: %s\n", $e.code);
    }
}
```
