# Tony Jagodka

I build software that can prove what it did — supply-chain evidence, agent accountability, and payment
infrastructure. I work solo, with Claude Code as the build engine: it writes and refactors; I review, steer, and own every commit.

**Open to contract and full-time engineering work** → 📫 **tjagodka@gmail.com** · 🌐 [tonyjagodka.com](https://tonyjagodka.com)

### Five things worth checking

- **A security bug found and fixed in actix-web.** Its HTTP client could read the wrong bytes as the next response. The fix shipped, and [the advisory](https://github.com/actix/actix-web/security/advisories/GHSA-fcfj-25hf-wjp3) credits me as reporter. They also merged [the fuzz harness that found it](https://github.com/actix/actix-web/pull/4403).
- **[Branchmates](https://github.com/DrVelvetFog/branchmates), a free, open source Mac app.** One window for the AI coding apps you already pay for, working as a team. You watch them work and approve what they change. *MIT*
- **33 pull requests merged into repos I don't own, across 15 organisations** — sigstore, Hugging Face,
  Anchore, the Zcash Foundation, the x402 standard (Linux Foundation), OpenMed, Nodle, Tessera, probityai, attohttpc, pydicom, NVIDIA, Foliant, OpenVEX, actix. Someone else's maintainer decided
  each one was worth carrying, which is the only review that counts. → [the full ledger](UPSTREAM.md)
- **[Source Review Coverage](https://github.com/marketplace/actions/source-review-coverage) on the GitHub
  Marketplace.** One line of CI that makes "two people approved this" something a stranger can recompute
  offline. Validated against 810 production merges with zero false positives. *Apache-2.0*
- **Eight upstream projects audited in a day** — CPython, pydicom, attohttpc, feedparser, Ersilia, purldb,
  plus two private security reports. Both are now fixed and public: NLnet Labs fixed all four bugs I found in
  their Rust DNS library, a soundness bug among them, and
  [RUSTSEC-2026-0310](https://rustsec.org/advisories/RUSTSEC-2026-0310.html) credits me by name.
  A CPython fix for `http.client` hanging on some 204 and 304 responses is [open, awaiting core review](https://github.com/python/cpython/pull/157952).
  Since then, a fuzz target on syft's SBOM decoder showed that a *valid* SPDX file could crash Anchore's
  grype scanner → [anchore/syft#5326](https://github.com/anchore/syft/pull/5326) *(merged)*, and a round-trip
  target caught syft writing SBOMs it couldn't read back → [#5349](https://github.com/anchore/syft/pull/5349) *(merged)*.
  → [every finding, and the method](UPSTREAM.md)

### What I work in

Projects in **Python · TypeScript · Go · Rust · Swift · Solidity / Move** — CI and release engineering, in-toto and Sigstore
provenance, protocol spec work, and production services I keep running. Anthropic-certified:
[AI Fluency: Framework & Foundations](https://verify.skilljar.com/c/kuyf7jp4pcy7) · [Claude 101](https://verify.skilljar.com/c/54jmzoa392au) (2026).

### Also live

[An x402 facilitator settling on Sui mainnet](https://github.com/DrVelvetFog/sui-x402-facilitator) · [`por-sdk` on npm](https://www.npmjs.com/package/por-sdk) · text adopted into a published [IETF Internet-Draft](https://datatracker.ietf.org/doc/draft-morrison-consent-settlement/), credited as Antoni Jagodka

**→ [The long version, with the full engineering record](PORTFOLIO.md)**

---

📫 **tjagodka@gmail.com** · 𝕏 [@DrVelvetFog](https://x.com/DrVelvetFog) · 🌐 [portfolio](https://tonyjagodka.com) · 💖 [sponsor the OSS](https://github.com/sponsors/DrVelvetFog)

*Lines I don't cross: no custody · no token-for-money sales · no PII capture · honest labeling
(testnet/unaudited stated plainly). The fourth wall, on the other hand, is fair game.*
