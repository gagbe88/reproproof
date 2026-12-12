# ReproProof

**Bug reports you can prove were yours, without publishing the bug before it is fixed.**

I am George Terlumun, an Android tester and bug hunter in Nigeria. I built this from the part of testing nobody puts in a demo: getting credit for a real find.

Testers lose credit in three ordinary ways. Somebody files the same bug an hour later and nobody can prove who was first. A maintainer says a report cannot be reproduced, with no record of who actually tried and on what device. Or the details leak in public before there is a fix.

ReproProof is a Gno realm that keeps that record honestly.

## Live

Mainnet path and link go here after the mainnet deploy, as the hackathon asks.

Testnet (Onyx, chain `onyx-1`): `gno.land/r/g18ydjcvppa0ntlmwkkvn4wsteh6y5qeut0c54ng/reproproof`
https://onyx.testnets.gno.land/r/g18ydjcvppa0ntlmwkkvn4wsteh6y5qeut0c54ng/reproproof

Deployer: `g18ydjcvppa0ntlmwkkvn4wsteh6y5qeut0c54ng`

## How it works

1. **Commit.** The tester hashes `salt|title|summary` with SHA-256 on their own machine and posts only the hash plus a component fingerprint like `wallet/send/retry`. The block height is the priority timestamp. A later report on the same component in the same program is linked to the first one at commit time, so duplicates are visible before anyone wastes a triage cycle.
2. **Reproduce.** Other registered testers attest that they reproduced it, or could not, and name the device or build. Nobody can attest to their own report, and nobody attests twice. A could not result is kept, not hidden, because a bug that only fires on one low end Android build is still a bug.
3. **Triage.** Only the program owner accepts, rejects or marks a report fixed. Claimed and final severity both stay on the record, so inflation and quiet downgrades are equally visible.
4. **Reveal.** After triage the reporter may reveal the report. The realm hashes the exact words with the salt and refuses the reveal unless it matches the original commitment. One changed word fails. Priority is evidence, not an argument.

Reputation is recomputed from the ledger on every read. Confirmed reports earn severity points, duplicates earn half, honest reproduction earns credit, rejected reports cost points so spraying guesses loses. There is no token, no money in the realm, and no admin who can edit a score.

## Why Gno fits

The realm is the product. State, rules and its own pages live on chain, the source a tester trusts is the source that runs, and `crypto/sha256` in the standard library means reveal verification happens in the realm itself rather than in a server I control.

## Try it

Use the Actions tab on gnoweb, or gnokey:

```sh
REMOTE=https://rpc.onyx.testnets.gno.land:443
PKG=gno.land/r/g18ydjcvppa0ntlmwkkvn4wsteh6y5qeut0c54ng/reproproof
# hash your report locally first. Never send the salt anywhere until reveal.
printf 'my salt|My title|My summary' | sha256sum
gnokey maketx call -pkgpath $PKG -func RegisterTester -args yourhandle -args "Android 14, Tecno Spark" -gas-fee 2000ugnot -gas-wanted 5000000 -chainid onyx-1 -remote $REMOTE yourkey
gnokey maketx call -pkgpath $PKG -func CommitReport -args 1 -args wallet/send/retry -args <64 hex hash> -args high -gas-fee 2000ugnot -gas-wanted 5000000 -chainid onyx-1 -remote $REMOTE yourkey
```

Pages: the home ledger, `report/1` for a full report record, `tester/gagbe88` for a tester passport.

## Tests

```sh
cd r/reproproof && gno test -v .
```

Four tests, all passing on gno v1.8.1: the full sealed to fixed to revealed lifecycle including a tampered reveal that must fail, duplicate linking and identical commitment rejection, every guard (handle theft, self attestation, double attestation, stranger triage, bad hash, bad severity, rejection scoring), and markdown escaping with bounded rendering.

## Honest limits

A fingerprint is a component name, so two different bugs in one component will be linked as possible duplicates. That is deliberate: it flags them for a human instead of pretending a string can judge bugs. The realm proves priority and records reproduction. It does not pay anyone, and a program owner can still triage badly, but now they do it in public.

Next, if this survives the hackathon: program scope pages with severity tables, exportable tester passports, and a small CLI that hashes and commits in one step so testers never handle a salt by hand.

MIT.
