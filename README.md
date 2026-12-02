# eCash Connect

eCash Improvement Proposals (EIPs) for the eCash Connect protocol — a
scan-to-connect wallet identity protocol for eCash platforms.

Scan a QR code. Connect your wallet to any eCash platform. No passwords, no
API keys to paste — one Nostr identity, derived from your wallet's own seed,
signed once per platform.

| EIP | Title | Status |
| --- | --- | --- |
| [EIP-1337](eip-1337.md) | eCash Connect: a scan-to-connect wallet identity protocol | Draft |

**Numbering.** 1337 is the placeholder for a proposal awaiting number
assignment by the EIP editors (the BIP process convention for unnumbered
proposals). **EIP-1 is reserved** for the future EIP process document
("EIP Purpose and Guidelines").

## Live resources

- **This repository (EIP-1337) is the canonical full specification.**
- **Non-technical overview:** <https://sidecoin.app/ecash-connect>
- **Testbed (offer QR + polling):** <https://sidecoin.app/connect>
- **Reference implementations:**
  - Wallet-side module: [`packages/shared/src/connect/`][sidecoin] in the
    sidecoin monorepo (offer grammar, §5 signing, response URL, Android
    `ecashconnect://` deep links)
  - Platform-side worker: [sidechain.fun](https://sidechain.fun) —
    verifier, KV sessions, D1 profiles (implementation repo is private;
    the live deployment is the reference)

Discussion: [open an issue](https://github.com/APECSdev/ecash-connect/issues).
This is a draft. Rip it apart.

[sidecoin]: https://github.com/APECSdev/sidecoin

## License

BSD-2-Clause — see [EIP-1337](eip-1337.md#copyright).
