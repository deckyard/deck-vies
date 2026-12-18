<!-- SPDX-License-Identifier: LGPL-3.0-only -->
<!-- SPDX-FileCopyrightText: Copyright (C) 2026 mplx <mplx@jennifer-lang.dev> -->

# @deckyard/vies

EU VAT number validation through VIES™, the European Commission's VAT
Information Exchange System: the check a seller makes before invoicing a
business customer in another member state without VAT (reverse charge).
VIES asks the member state's own register, so its answer is the authority.

## Conventions

Snippets assume this import:

```jennifer
import "@deckyard/vies/" as vies;
```

## Guides

| Page | What it covers |
|---|---|
| [Checking a number](checking.md) | checking a VAT number, and normalising it first |
| [Errors and retries](errors.md) | `ViesError`, retries and the error kinds |
| [Availability](availability.md) | VIES's availability endpoint, and the test service |

## Trademarks

VIES™ and other product and company names may be trademarks of their
respective owners. They are used only to identify the products this deck
works with. This deck is an independent project, not affiliated with,
sponsored or endorsed by the European Commission.
