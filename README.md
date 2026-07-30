# Hom3
Desktop, Mobile, custom OS, and Hardware. Mostly source-viewable. 2,600 line rust os may go open source. Mobile HOM3 deck targeting launch on crowd supply.

**Sovereign, local-first computing.**

HOM3 Technologies builds software, hardware, and an operating system for people who want computing that is local, verifiable, and theirs. Everything runs on your machine. Nothing phones home.

[hom3.org](https://hom3.org)

---

## Principles

- **Local-first.** Full function offline. Airgap-capable by design.
- **No tracking.** No analytics, no cookies, no telemetry. Not reduced — absent.
- **Verifiable.** Every release ships with SHA-256 checksums and Ed25519 signatures. Don't trust — verify.
- **Provenance.** Append-only, Bitcoin-anchored logbook for artifacts and events. Patent pending.
- **Yours.** Your keys, your data, your hardware.

## The line

| Project | What | Status |
|---|---|---|
| **HOM3** | Local-first AI workspace — macOS · Windows · Linux | V2 shipping — [HOM3 Desktop Github](https://github.com/onePaulKrause/hom3-desktop) |
| **HOM3 MobileDeck** | Handheld sovereign terminal (RK3588) | Crowd Supply, upcoming — [hom3.org/deck](https://hom3.org/deck) |
| **HOM3os** | Purpose-built OS for HOM3 hardware | released Boot-Init MIT — [OS Github](https://github.com/onePaulKrause/hom3init) |
| **identitytrusts** | Provenance & watermarking primitives — Ed25519 · SHA-256 · DCT/QIM | [identitytrusts.org](https://identitytrusts.org) |
| **LVL5** | Falling blocks in five dimensions. Because we could. | [lvl5.hom3.org](https://lvl5.hom3.org) |

## Verify

Current release — HOM3 v2
```
Artifact	SHA-256
`hom3v2official.zip`	`9bc295b368ac75dbd5f5594def6af28160743a43921b2ce84a55ddde82b7e821`
```
One file, every platform — Windows · macOS · Linux. Windows and Linux install
fully offline; macOS fetches its vendored wheels once on first install.
Mirrored at hom3.org/sha — the artifact and its hash
never live on only one channel.

Verify your download:
```
Windows   Get-FileHash hom3v2official.zip -Algorithm SHA256
macOS     shasum -a 256 hom3v2official.zip
Linux     sha256sum hom3v2official.zip
```

If a hash doesn't match, don't run it. Tell us.

## Roadmap

1. Signing key publication + anchor - DONE
2. `/proofs` — checksums and signatures for all shipped builds - DONE
3. Provenance whitepaper — V1 released [Whitepaper v1](https://hom3.org/whitepaper)
4. HOM3os source release - DONE [Hom3init](https://github.com/onePaulKrause/Hom3init)
5. HOM3 Deck hardware documentation - DONE [Hackaday project Hom3](https://hackaday.io/project/206158-hom3-sovereign-compute-going-mobile-soon)
6. Packages: Umbrel · Start9 - Docker
7. MobileHom3 Deck pre-order
8. Full integrated Sovereignty Stack Available

No dates. Hashes first, promises second.

## Manifesto

[hom3.org/manifesto](https://hom3.org/manifesto)

## Ethos

[Hom3 Ethos - source verified](https://hom3.org/demo/ethos)

## Demo

[Hom3 WebDemo](https://hom3.org/demo)

## License

Per-subtree — see `LICENSE` files. HOM3os licensing will be announced with its source release.

---

*Patent pending.*

.-. 1<3 Paul Krause
