# Vessel

API gateway routing policy in native Blood.

## Implemented

Longest segment-prefix selection, trusted service identifiers, rejection of ambiguous paths and duplicate routes.

## Verify

Blood 0.0.27 (b574eb11):

```sh
blood check
blood lint
blood test --engine vm
```

Three executable VM tests exercise the application-specific API.

## Limits

No HTTP server or proxy yet. Use upstream http and TLS; request normalization and authentication must be enforced at transport boundary.

Pre-alpha development library. [Ecosystem roadmap](https://github.com/SamiAhmed7777/bloodline/blob/main/ECOSYSTEM.md). MIT software license.
