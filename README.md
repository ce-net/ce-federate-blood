# CE-Net Open Federation Core (Pure Blood 0.0.26) (`ce-federate-blood`)

- **Canonical URI:** `ce://federate`
- **License:** Dual-licensed under `MIT OR Apache-2.0`

## Overview

Pure Blood 0.0.26 federation cell with multi-seed bootstrap rings, BLAKE3 manifest verification, founder-lock prevention, and ce-host-node.sh.

## Security Guarantees

- **CE-SCOPE-20 Default-Deny:** Capability-gated access with pure `ce://` addressing and zero loopback router leaks.
- **4 Hardware Personal-Signature Passkey Locks:** `Pay`, `SignLegal`, `PermanentDelete`, and `ExternalSend` strictly route to `ce://approve`.
- **Zero Secrets:** Fail-closed 10-family secret scrubbing enforced.
