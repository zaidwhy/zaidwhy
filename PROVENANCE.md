# Provenance

This repository is the GitHub profile of **Zaid Ali Syed** ([@zaidwhy](https://github.com/zaidwhy)).

Everything on the profile page - the writing, the artwork, the research results - is original work. This file exists so that authorship can be checked rather than assumed.

## Identity

```
Zaid Ali Syed
ORCID    0009-0003-4313-1510   https://orcid.org/0009-0003-4313-1510
ed25519  EFE9 4832 B2B9 80D9 B583  91F2 8FAA BCC1 B1AC 09E5
```

The ORCID iD is a permanent identifier bound to me personally and is the authoritative record of what I have authored.

The public key is in this repository as [`zaid-pubkey.txt`](zaid-pubkey.txt).

## What is signed

- **Commits.** I sign commits with the key above, and GitHub shows those as *Verified* when the commit email matches the key. Not every commit in my name does: some are unsigned, and some are signed but carry an email or a key GitHub cannot match. The nightly activity bot (`github-actions[bot]`) makes unsigned `auto:` commits that only refresh the activity list. A missing badge is therefore not proof that a commit is not mine; a *Verified* one is the check to rely on.
- **This statement.** [`PROVENANCE.sig.txt`](PROVENANCE.sig.txt) is a clear-signed authorship assertion covering the artwork and research listed in it.

## How to verify

```bash
# Import the key and check the fingerprint matches the one above.
gpg --import zaid-pubkey.txt
gpg --fingerprint zaidsyed7021@gmail.com

# Verify the signed authorship statement.
gpg --verify PROVENANCE.sig.txt

# Verify commit signatures on any of my repositories.
git clone https://github.com/zaidwhy/augur && cd augur
git log --show-signature -3
```

## On the artwork

The artwork on the profile page is the Neo-Kyoto header film (`assets/neokyoto-hero.webp`, with `assets/neokyoto-hero-phone.webp` for phones), rendered from my own three.js scene in [`scripts/neokyoto/`](scripts/neokyoto/), and seven hand-authored plates (`roadmap`, `failure-ledger`, `flake-laundering`, `coldread-curves`, `augur-drift`, `kernel-map`, `chain-of-custody`), restyled by my own script into the film's palette. Each plate carries an authorship manifest in its source, including the fingerprint above. The earlier survey plates drawn by `scripts/core_sample.py` and `scripts/plates.py`, and `nameplate.svg`, stay in [`assets/`](assets/) but are no longer shown. Everything is served from this repository, so if you find it rendering on a page that is not mine, it is being loaded from here.

## On the research

The findings referenced on the profile page live in their own repositories with raw data and reproduction scripts:

- [COLD READ](https://github.com/zaidwhy/coldread) - the anonymity half-life belongs to the reader
- [AUGUR](https://github.com/zaidwhy/augur) - the effective epistemic date of time-locked language models

Both are archived with a permanent DOI and carry `CITATION.cff`. Cite those records rather than a copy.

## Reuse

Most of the code in my repositories is MIT licensed, and each of those carries a LICENSE file - use it, with the copyright notice retained as the licence requires. The prose and artwork on this profile are not part of that grant: **(c) 2026 Zaid Ali Syed, all rights reserved.**

If you want to build a profile like this one, take the idea, not the file. The idea is the interesting part anyway: make every claim link to the artifact that proves it.
