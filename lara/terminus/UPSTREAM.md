# Vendored Terminus

This directory contains the Terminus ANE kernel read/write primitive, vendored
for LARA's iOS 27.0 - 27.2.1 backend.

- Upstream: https://github.com/Revealer-team/Terminus
- Build/profile source: https://github.com/shardmods/Terminus-ios27-build
  (commit `0c286ac1`), which adds the `iPhone18,3` / `24A446` (iPhone 17,
  iOS 27.0.1) target profile, the `zero_h18_10_template.hwx` carrier and the
  unsigned-IPA build workflow.
- Terminus is licensed under GPL-3.0 (see `LICENSE.txt`).
- `iphone18,3-24a446.json` is the offline derivation record for the iPhone 17
  profile. Its runtime validation is still pending upstream.
