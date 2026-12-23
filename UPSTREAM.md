# Upstream — the full ledger

Every contribution I've made to code I don't own: merged, open, declined, and under embargo. Statuses are
current as of **2026-12-23** and each one links to the thread, so anything here can be checked rather than
taken on my word.

Eleven problem domains — HTTP framing, DNS zone files, DICOM medical imaging, medical NLP, RSS parsing,
supply-chain signing, SBOM formats, container image builds, package metadata, an L1 bridge, and a local-AI
IDE — across **Python, Rust, Go, TypeScript and Solidity**.

---

## Merged — 33 pull requests, 15 organisations

| Project | Domain | Lang | What |
|---|---|---|---|
| [openmed](https://github.com/maziyarpanahi/openmed) ×11 | medical NLP | Python | Release provenance end to end: a run-ledger binding every artifact to the gate decision that cleared it, the rollback decision that consumes it, Sigstore release signing, a catalog-coherence CI gate, a model-registry rekey, a multimodal preflight pair, and a decoded-memory planner for multimodal batches. Shipped as the headline feature of **OpenMed 2.1.0**, whose release notes thank me by name. Later, a release-build check that the built wheel and sdist carry the same Python and PEP 639 license metadata as `pyproject.toml` → [#5519](https://github.com/maziyarpanahi/openmed/pull/5519). |
| [huggingface.js](https://github.com/huggingface/huggingface.js) ×2 | ML tooling | TypeScript | `language()` used `code in TABLE`, and `in` walks the prototype chain — so `language("toString")` returned a *function* out of a signature typed `Language \| null`. Separately, a completed SHA-256 hash left its abort listener attached, so a later abort killed a worker already returned to the pool. |
| [sigstore-python](https://github.com/sigstore/sigstore-python) | supply-chain signing | Python | `Statement(contents=…)` swallowed the pydantic `ValidationError`, so three different failures all surfaced as one bare `malformed in-toto statement` with no `__cause__`. |
| [syft](https://github.com/anchore/syft) ×2 | SBOM formats | Go | A *valid* SPDX 2.3 document crashed both syft and grype, Anchore's vulnerability scanner. When the package the document describes is a file with no supplier (an optional field), `fileSource` dereferenced the nil supplier that `containerSource`, right above it, already checked. The same fix drops JSON `null` list entries that panicked elsewhere in the same decoder. The first crash came from a native Go fuzz target on `format.Decode`, about five minutes in, answering a 2022 maintainer request for fuzzing ([grype#981](https://github.com/anchore/grype/issues/981)). A round-trip target then caught syft writing SPDX it couldn't read back: with no source name, the root package got an empty `PackageName`, which SPDX requires, and tag-value output dropped the line entirely. |
| [agent-evidence-vocabulary](https://github.com/probityai/agent-evidence-vocabulary) ×2 | agent evidence | YAML / JSON | A crosswalk filing the aee-e2 verifier against a closed vocabulary for agent-evidence claims, plus the refusal-code mapping requested on [in-toto/attestation#570](https://github.com/in-toto/attestation/issues/570): 63 codes on each side, zero verbatim overlap, and 28 pairs that refuse exactly the same statements across the 209 reject vectors. A follow-up moved aee-e2's result row from *inferred* to *recomputed*, after recounting all 61 accepted rows from the raw first run rather than copying the total. |
| [x402](https://github.com/x402-foundation/x402) ×5 | payments standard | TypeScript | Cross-SDK `exact` error-code parity — the TS SDK was the lone outlier against Go and Python. Now sits in a Linux Foundation project. Later, added Sui to the standard's CAIP-2 identifier and token-support registries → [#3804](https://github.com/x402-foundation/x402/pull/3804) — with the default-asset rows deliberately left out, because `@x402/sui` ships no `defaultAssets.ts` yet and rows there would document dollar-string pricing that doesn't work. And my facilitator is now in the standard's official facilitators directory → [#2619](https://github.com/x402-foundation/x402/pull/2619), opened in June and carried through a force-push closure, a rebase past 220 upstream commits, and a signed-commit requirement before it merged. And wrote the spec text for an optional `jwk` in the header of signed offers and receipts → [#3519](https://github.com/x402-foundation/x402/pull/3519): a verifier MAY use it instead of resolving `kid`, `kid` stays required, and a mismatch is a reject, so a key carried inside the artifact can't vouch for itself. Then the TypeScript SDK support for it → [#4811](https://github.com/x402-foundation/x402/pull/4811): signing can include the key, verifiers reject a mismatch, and private or symmetric key material is refused before it reaches a header. |
| [Nodle rollup](https://github.com/NodleCode/rollup) | L1 bridge | Solidity | Migrated the bridge's deposit and quote paths off the deprecated ZKsync Mailbox to Bridgehub. Commits landed with authorship preserved after the maintainer validated them against forked mainnet state. |
| [Tessera](https://github.com/neuratile/Tessera) | local-AI IDE | Rust | A `recovery_hint()` API across the error types. |
| [zebra](https://github.com/ZcashFoundation/zebra) ×2 | Zcash consensus node | Rust | Two peer-facing resource bounds in the node's network path. A transaction `getdata` request looked every requested ID up in the mempool before any limit applied, so one peer could force oversized work; the fix caps the ID set to the protocol's 25,000-item `inv` constant before the lookup → [#11722](https://github.com/ZcashFoundation/zebra/pull/11722), closing [#10566](https://github.com/ZcashFoundation/zebra/issues/10566). Earlier, `zcash_deserialize_bytes_external_count` trusted a peer-supplied length arriving off the wire before any byte is read; the buffer now grows with delivered bytes (`take` + `read_to_end` under `MAX_INITIAL_ALLOCATION`) instead of trusting the claim, failing closed on a short reader → [#11420](https://github.com/ZcashFoundation/zebra/pull/11420). |
| [attohttpc](https://github.com/sbstp/attohttpc) | HTTP client | Rust | `BodyReader::new` ignored both status and method, so HEAD responses with `Content-Length` — nearly all of them — plus every 204 and 304 hung until the timeout. 3.0s → 2ms after the fix → [#202](https://github.com/sbstp/attohttpc/pull/202), closing [issue #201](https://github.com/sbstp/attohttpc/issues/201). |
| [pydicom](https://github.com/pydicom/pydicom) | medical imaging | Python | Encapsulated Pixel Data with fewer frames than `NumberOfFrames` raised a bare `StopIteration` — which inside `map()` **silently truncates**, dropping the malformed scan *and every good one after it*. They already warned on excess frames; missing frames were never handled. Now a `ValueError` naming both counts → [#2372](https://github.com/pydicom/pydicom/pull/2372), closing [issue #2371](https://github.com/pydicom/pydicom/issues/2371). |
| [SkillSpector](https://github.com/NVIDIA/SkillSpector) | agent-skill security scanner (NVIDIA) | Python | Scanning my own plugin produced 144 "unpinned dependency" findings that were really the version ranges npm records *inside* `package-lock.json` for transitive packages. The fix scopes that rule to the manifest; lockfiles still feed the resolved-version vulnerability checks → [#1105](https://github.com/NVIDIA/SkillSpector/pull/1105), closing [issue #1104](https://github.com/NVIDIA/SkillSpector/issues/1104). |
| [Foliant](https://github.com/gazoy/foliant) | agent spending policy | Markdown / JSON | Wrote §7.4 of its spending-policy specification, *one account across several ledgers*: three ways to bound one account that spends on several chains, four rules for lagging copies of its budget, the limit on what can still slip through, and three conformance vectors, two of them from bugs my own fuzzing found. The section is part of the extension now proposed to the x402 standard → [#1](https://github.com/gazoy/foliant/pull/1) · [x402#4681](https://github.com/x402-foundation/x402/pull/4681) *(open)* |
| [go-vex](https://github.com/openvex/go-vex) | vulnerability exchange (VEX) | Go | The library had no fuzz tests. Added four native Go fuzz targets — the parser, format detection across the current, v0.0.1 and CSAF formats, the validator, and CSAF decoding — plus a CI job that runs them on every pull request → [#288](https://github.com/openvex/go-vex/pull/288). The round-trip check failed straight away on the existing testdata: a document with no timestamp was written as `"timestamp": ""`, which `Parse` then rejected. The maintainer fixed that in [#292](https://github.com/openvex/go-vex/pull/292). |
| [actix-web](https://github.com/actix/actix-web) | HTTP framework | Rust | The cargo-fuzz harness that found the advisory below, merged upstream: request, response and WebSocket codec targets. The response target follows the client's head-then-payload codec handoff, so a crash means the decoder broke a promise, not that the harness misused it → [#4403](https://github.com/actix/actix-web/pull/4403). |

## Credited in the maintainer's own fix

Four bugs from one fuzzing run of NLnet Labs' Rust DNS library, reported privately and fixed in
**domain 0.12.3** (25 Sep 2026). The release notes and the RustSec advisory,
[RUSTSEC-2026-0310](https://rustsec.org/advisories/RUSTSEC-2026-0310.html), credit me by name alongside
the other reporters, including an independent report from Qifan Zhang of Palo Alto Networks.

| Project | Lang | What |
|---|---|---|
| [NLnetLabs/domain#730](https://github.com/NLnetLabs/domain/pull/730) | Rust | **Soundness.** The zone-file scanner's UTF-8 decoder accepted overlong encodings, then built a `&str` with `from_utf8_unchecked`, so a safe API could hand back a string that isn't valid UTF-8. That's undefined behaviour, and a bypass for any code that validates by characters. The same root cause let an overlong `;` trip an internal assertion. |
| [NLnetLabs/domain#736](https://github.com/NLnetLabs/domain/pull/736) | Rust | Any TXT record with no data, like `a. 300 IN TXT`, panicked with an index out of bounds. |
| [NLnetLabs/domain#725](https://github.com/NLnetLabs/domain/pull/725) | Rust | An integer overflow in the zone-file `Scan` implementation for unsigned integers: `checked_mul` guarded the multiply but `+=` was unchecked, so a release build silently wrapped. `MX 65536` parsed as preference `0`. |

One more, from the bodiless-status class described under the method below. actix-web's HTTP/1 client read a
body on 1xx, 204 and 304 responses that carried `Content-Length`, so on a keep-alive connection it swallowed
the start of the next response. Reported privately with a repro and a patch; Rob Ede fixed it in
**actix-http 3.20.4** ([#4398](https://github.com/actix/actix-web/pull/4398)) and published
[GHSA-fcfj-25hf-wjp3](https://github.com/actix/actix-web/security/advisories/GHSA-fcfj-25hf-wjp3) (Medium), which credits me as reporter.

## Open — under review

| Project | Domain | Lang | What | Status |
|---|---|---|---|---|
| [cpython#157952](https://github.com/python/cpython/pull/157952) | HTTP stdlib | Python | `http.client` hung forever reading a 204 or 304 that carried `Transfer-Encoding: chunked`. `begin()` set `length=0` for bodiless statuses but left `self.chunked=True`, and `read()` only guarded HEAD — so no timeout, no error, just a stall. Inherited by urllib3 and requests. RFC 9112 §6.1 explicitly permits that response. ([issue #157951](https://github.com/python/cpython/issues/157951)) | **approved**, awaiting a core dev |
| [osv-scalibr#2461](https://github.com/google/osv-scalibr/pull/2461) | dependency scanning | Go | A `pubspec.lock`, `renv.lock` or `bun.lock` containing just `null` made its extractor panic, and the panic took down the whole scan, reproduced on released osv-scanner v2.6.0 with a 5-byte file. An earlier fix (#1903) added the nil check to four other extractors and missed these three. Found by fuzzing the lockfile extractors. | open |
| [apko#2523](https://github.com/chainguard-dev/apko/pull/2523) | container image builds | Go | apko had no fuzz targets. Added two for the APKINDEX parser, and the round-trip one failed in 65 seconds: `bufio.ScanLines` strips exactly one trailing `\r`, so a package named `0\r` is written back as `0`. That's a name change on the seam where melange writes indexes and apko reads them back. ([issue #2522](https://github.com/chainguard-dev/apko/issues/2522)) | open |
| [purldb#907](https://github.com/aboutcode-org/purldb/issues/907) | package metadata | Python | Proposal: collect publisher provenance attestations for PyPI and npm packages. | open |
| [feedparser#599](https://github.com/kurtmckee/feedparser/issues/599) | RSS parsing | Python | `parse()` is contracted never to raise — it sets `bozo` instead. Fuzzing found ~12 root-cause families that escape it on the released version. Three fixed, ten more minimized and tabled in the issue. | closed by me, not pursuing |

## Declined — and why

Worth listing, because a ledger that only shows wins isn't a ledger.

- **[feedparser#600](https://github.com/kurtmckee/feedparser/pull/600)** — closed by the maintainer as
  AI-generated. The three bugs it fixed are real and reproduce on the released version; they're still
  documented in issue #599 for whoever wants them.
- **[ersilia#1923](https://github.com/ersilia-os/ersilia/pull/1923)** — `ersilia close` left the served model
  process running. Closed because their team already had a fix in flight.

## Under coordinated disclosure

Details withheld until the maintainers ship. Listed so the record is complete, not to claim credit early.

Nothing pending right now.

---

## The method

No mystery to it, and it's repeatable:

1. **Screen for the gap.** Rank a language's most-depended-on parser, encoding, network and crypto packages
   by downloads, then drop everything already in OSS-Fuzz. Of 349 popular Rust crates, 246 had no fuzz
   target. The same screen over 42 supply-chain security repos found 34 with no fuzz target in the repo,
   grype and syft among them, though grype's maintainers had asked for one in 2022. ⚠️ "No `fuzz/` directory" is *not* the same as unfuzzed — several are fuzzed downstream by a
   consumer. Check for that before spending an evening.
2. **Fuzz the *published* version,** not just `main`. A bug that only exists on a development branch isn't
   affecting anyone yet.
3. **Triage against the contract.** Most crashes are worthless — a panic from misusing an API isn't a bug.
   The valuable ones violate something the project actually promises, or an RFC it claims to implement.
4. **Generalize the class.** The CPython, attohttpc and actix findings are one bug — *bodiless HTTP statuses
   whose framing headers are still honored* — found by taking a single actix discovery and sweeping eleven
   HTTP clients across four languages with one raw-socket server. Five were correct. Three were not.
5. **Ship the smallest fix with a regression test that fails without it,** plus the project's own changelog
   format. Then report it the way that project's `SECURITY.md` asks, which sometimes means telling nobody
   publicly for a while.

Findings are agent-assisted and I say so on the thread when a project asks. The reproduction, the fix and the
test are the part that matters, and those either hold up or they don't.

**→ [back to the profile](README.md)** · [the long-form portfolio](PORTFOLIO.md)
