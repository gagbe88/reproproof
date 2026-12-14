---
name: reproproof-sealed-bug-ledger
description: Seal a bug report with a hash first commitment so priority, duplicates, reproduction attestations, and triage are provable without publishing the bug before it is fixed. Use when a tester or bug hunter needs credit for a find, or a program owner needs a public triage record nobody can quietly edit.
license: MIT
---

# ReproProof Sealed Bug Ledger

ReproProof is a hash first bug ledger on Gno.land. The reporter hashes the exact report locally with a salt and posts only the hash plus a component fingerprint. Block height is priority. The bug text stays private until reveal, and reveal is refused if one word changed.

Live demo, no wallet needed: https://gagbe88.github.io/reproproof/
Realm package: `gno.land/r/g18ydjcvppa0ntlmwkkvn4wsteh6y5qeut0c54ng/reproproof`

## Workflow

1. Write the report as `salt|title|summary`. Keep the salt and exact words safe, reveal needs them byte for byte.
2. Hash locally, for example `printf 'my salt|My title|My summary' | sha256sum`. Never post the salt or text at commit time.
3. Register as a tester with your handle and device or build, then commit the 64 hex hash with a component fingerprint such as `wallet/send/retry` and your claimed severity.
4. A second report with the same fingerprint links as a possible duplicate of the first, so duplicates are visible early instead of after a payout argument.
5. Independent testers attest reproduced or could not reproduce, naming device or build. Self attestation and double attestation are rejected. A could not reproduce on one low end build is kept as evidence, not deleted.
6. Only the program owner triages: accepted, rejected, or fixed, with claimed and final severity both public.
7. After the fix, reveal the exact salt, title, and summary. The realm rehashes and verifies, or refuses a tampered reveal.

## Rules that keep it honest

- Reputation is recomputed from the ledger on every read. No admin can edit a score.
- Confirmed reports earn severity points, duplicates earn half, honest reproduction earns credit, rejected reports cost points so spraying guesses loses.
- A fingerprint is a component name, so two different bugs in one component link as possible duplicates. That flags for a human, it does not pretend a string can judge bugs.
- The ledger proves priority and records reproduction. It does not pay anyone, and a program owner can still triage badly, but now they do it in public.

## Verify

Run `cd r/reproproof && gno test -v .` Four tests pass, including tampered reveal must fail, duplicate linking, and every guard: handle theft, self attestation, double attestation, stranger triage, bad hash, bad severity, rejection scoring.
