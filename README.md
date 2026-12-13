# ReproProof

**Bug reports you can prove were yours, without publishing the bug before it is fixed.**

[![Judge demo](https://img.shields.io/badge/judge_demo-no_wallet_needed-7ee2a8)](https://gagbe88.github.io/reproproof/)
[![BUIDL](https://img.shields.io/badge/DoraHacks-BUIDL_54319-blue)](https://dorahacks.io/build/54319)
[![Tests](https://img.shields.io/badge/gno_tests-4_passing-green)](#tests)

I am George Terlumun, an Android tester and bug hunter in Nigeria. I built this from the part of testing nobody puts in a demo: getting credit for a real find.

![ReproProof judge demo](screenshots/demo.png)

## Verify in 60 seconds

1. Open the judge demo, seal a report, file the duplicate, attest, triage, then try revealing with one word changed. It is refused. Reveal exact and it verifies. Real SHA-256 runs in your browser, no wallet needed.
2. Read the realm source in `r/reproproof/reproproof.gno`. The realm is the product, state, rules and pages on chain.
3. Run tests: `cd r/reproproof && gno test -v .` Four tests pass, including tampered reveal must fail.
4. Check deployment below. Honest status is stated, nothing is dressed up.

## Honest status

| Item | State |
|---|---|
| Onyx deployment | Verified, height 1,800,915, tx `K/c53d+plnIn5QfxbpcR0vPihP19IvpCjM5s/auIwDE=` |
| Package | `gno.land/r/g18ydjcvppa0ntlmwkkvn4wsteh6y5qeut0c54ng/reproproof` |
| Realm page | https://onyx.testnets.gno.land/r/g18ydjcvppa0ntlmwkkvn4wsteh6y5qeut0c54ng/reproproof |
| GPAS enablement | Pending approver. Realm renders once enabled, seeding then verified by qrender before any live ledger claim |
| Judge demo | Browser simulation of realm rules, clearly labelled, real SHA-256 |
| DoraHacks | https://dorahacks.io/build/54319, under organizer review |

## The problem

Testers lose credit in three ordinary ways. Somebody files the same bug later and nobody can prove who was first. A maintainer says cannot reproduce, with no record of who tried on what device. Or details leak before a fix.

## How it works

```text
Tester machine                    Gno realm                         Public
--------------                    ---------                         ------
salt|title|summary
  -> SHA-256 hash  --commit-->    hash + fingerprint + height  -->  sealed priority
                                  duplicate? link to first     -->  visible early
Other testers      --attest-->    device/build, no self/double -->  reproduction record
Program owner      --triage-->    claimed + final severity     -->  public decision
Reporter           --reveal-->    rehash exact words           -->  verified or refused
                                  reputation recomputed        -->  no admin edit
```

1. **Commit.** Hash locally, post only hash plus component fingerprint like `wallet/send/retry`. Block height is priority.
2. **Reproduce.** Independent testers attest reproduced or could not, naming device or build. Could not is kept, a bug on one low end Android build is still a bug.
3. **Triage.** Only program owner accepts, rejects or marks fixed. Claimed and final severity both public, inflation and quiet downgrades equally visible.
4. **Reveal.** Realm hashes exact words with salt, refuses unless it matches. One changed word fails.

Reputation is recomputed from the ledger on every read. Confirmed reports earn severity points, duplicates half, honest reproduction credit, rejected reports cost points so spraying guesses loses. No token, no money in the realm, no admin who can edit a score.

## Why Gno fits

State, rules and its own pages live on chain. The source a tester trusts is the source that runs. `crypto/sha256` in the standard library means reveal verification happens in the realm itself, not a server I control.

## Try the realm

Use Actions on gnoweb, or gnokey:

```sh
REMOTE=https://rpc.onyx.testnets.gno.land:443
PKG=gno.land/r/g18ydjcvppa0ntlmwkkvn4wsteh6y5qeut0c54ng/reproproof
printf 'my salt|My title|My summary' | sha256sum
gnokey maketx call -pkgpath $PKG -func RegisterTester -args yourhandle -args "Android 14, Tecno Spark" -gas-fee 2000ugnot -gas-wanted 5000000 -chainid onyx-1 -remote $REMOTE yourkey
gnokey maketx call -pkgpath $PKG -func CommitReport -args 1 -args wallet/send/retry -args <64 hex hash> -args high -gas-fee 2000ugnot -gas-wanted 5000000 -chainid onyx-1 -remote $REMOTE yourkey
```

Pages: home ledger, `report/1`, `tester/gagbe88`.

## Tests

```sh
cd r/reproproof && gno test -v .
```

Four tests passing on gno v1.8.1: full sealed to fixed to revealed lifecycle including tampered reveal that must fail, duplicate linking and identical commitment rejection, every guard (handle theft, self attestation, double attestation, stranger triage, bad hash, bad severity, rejection scoring), markdown escaping with bounded rendering.

## Retention roadmap

**Month 3:** program scope pages with severity tables, exportable tester passports, first real testing program pilot, realm kept live on mainnet.

**Month 6:** one step CLI that hashes and commits so testers never handle salt by hand, duplicate fingerprint tuning with real programs, reputation export for hiring and bounty platforms.

## Honest limits

A fingerprint is a component name, so two different bugs in one component link as possible duplicates. Deliberate, it flags for a human instead of pretending a string can judge bugs. The realm proves priority and records reproduction. It does not pay anyone, and a program owner can still triage badly, but now they do it in public.

MIT. George Terlumun, gagbe88, Nigeria.

## Tester completion tracking

Finish all six demo steps and the page generates a random completion code locally. No wallet or personal data. Share the code through the prefilled GitHub feedback issue or a public reply so testers can be counted honestly by distinct codes. Page views are not counted as testers. See `TESTER-TRACKING.md`.
