# Tony Jagodka

I build software that can prove what it did — supply-chain evidence, agent accountability, and payment
infrastructure. Solo, end to end.

**Open to contract and full-time engineering work** → 📫 **tjagodka@gmail.com** · 🌐 [tonyjagodka.com](https://tonyjagodka.com)

### Four things worth checking

- **A fix approved into CPython.** `http.client` hung forever reading a 204 or 304 response that carried
  `Transfer-Encoding: chunked` — no timeout, no error, just a stall. Found it, reported it, fixed it in 20
  lines → [python/cpython#157952](https://github.com/python/cpython/pull/157952) *(approved, awaiting a core dev)*
- **32 pull requests merged into repos I don't own, across 15 organisations** — sigstore, Hugging Face,
  Anchore, the Zcash Foundation, the x402 standard (Linux Foundation), OpenMed, Nodle, Tessera, probityai, attohttpc, pydicom, NVIDIA, Foliant, OpenVEX, actix. Someone else's maintainer decided
  each one was worth carrying, which is the only review that counts. → [the full ledger](UPSTREAM.md)
- **[Source Review Coverage](https://github.com/marketplace/actions/source-review-coverage) on the GitHub
  Marketplace.** One line of CI that makes "two people approved this" something a stranger can recompute
  offline. Validated against 810 production merges with zero false positives. *Apache-2.0*
- **Eight upstream projects audited in a day** — CPython, pydicom, attohttpc, feedparser, Ersilia, purldb,
  plus two private security reports. Both are now fixed and public: NLnet Labs fixed all four bugs I found in
  their Rust DNS library, a soundness bug among them, and
  [RUSTSEC-2026-0310](https://rustsec.org/advisories/RUSTSEC-2026-0310.html) credits me by name. actix-web
  fixed the response desync I found in its HTTP client and published
  [GHSA-fcfj-25hf-wjp3](https://github.com/actix/actix-web/security/advisories/GHSA-fcfj-25hf-wjp3), which credits me as reporter, then merged the fuzz harness that found it ([#4403](https://github.com/actix/actix-web/pull/4403)).
  Since then, a fuzz target on syft's SBOM decoder showed that a *valid* SPDX file could crash Anchore's
  grype scanner → [anchore/syft#5326](https://github.com/anchore/syft/pull/5326) *(merged)*, and a round-trip
  target caught syft writing SBOMs it couldn't read back → [#5349](https://github.com/anchore/syft/pull/5349) *(merged)*.
  → [every finding, and the method](UPSTREAM.md)

### What I work in

**Python · TypeScript · Go · Rust · Swift · Solidity / Move** — CI and release engineering, in-toto and Sigstore
provenance, protocol spec work, and production services I keep running. Anthropic-certified:
[AI Fluency: Framework & Foundations](https://verify.skilljar.com/c/kuyf7jp4pcy7) · [Claude 101](https://verify.skilljar.com/c/54jmzoa392au) (2026).

### Also live

[An x402 facilitator settling on Sui mainnet](https://github.com/DrVelvetFog/sui-x402-facilitator) (independent,
non-custodial, listed in the [x402 standard's facilitators directory](https://github.com/x402-foundation/x402/pull/2619)) · [`por-sdk` on npm](https://www.npmjs.com/package/por-sdk) · [a signed and notarized macOS
desktop agent](https://github.com/DrVelvetFog/uig-studios-ai) · [Plummy](https://github.com/DrVelvetFog/plummy), a fully local
assistant on a drawer iPhone — her face-on-the-Mac commit was selected for [XERJ](https://github.com/xerj-org/xerj)'s public
Corpus Hub (~17k★) as a worked reference for coding agents · three agent-accountability tools —
[rv](https://github.com/DrVelvetFog/reversible) · [ev](https://github.com/DrVelvetFog/evidence-tier) ·
[xv](https://github.com/DrVelvetFog/verified-examples) · and text adopted verbatim into a published
[IETF Internet-Draft](https://datatracker.ietf.org/doc/draft-morrison-consent-settlement/), credited under
my legal name, Antoni Jagodka · and the multi-ledger section of an agent spending-policy spec, now
[proposed to the x402 standard](https://github.com/x402-foundation/x402/pull/4681).

**→ [The long version, with the full engineering record](PORTFOLIO.md)**

---

📫 **tjagodka@gmail.com** · 𝕏 [@DrVelvetFog](https://x.com/DrVelvetFog) · 🌐 [portfolio](https://tonyjagodka.com) · 💖 [sponsor the OSS](https://github.com/sponsors/DrVelvetFog)

*Lines I don't cross: no custody · no token-for-money sales · no PII capture · honest labeling
(testnet/unaudited stated plainly). The fourth wall, on the other hand, is fair game.*
