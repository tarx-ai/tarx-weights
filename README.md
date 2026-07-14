# tarx-weights

**Weights policy beachhead for TARX-OS**  
Zero lock-in. Mission-critical open tech for Enterprise & Government.

## Policy Matrix (Source of Truth)

| Class                        | Policy                                      | Self-healing | Notes |
|-----------------------------|---------------------------------------------|--------------|-------|
| **Enterprise / Government** | **OPEN**                                    | Yes (private deploys) | Zero lock-in path |
| **Human / local / personal**| **CLOSED** & fully user-controlled          | N/A          | Never open |
| **Supercomputer routing**   | Private product surface                     | —            | Not in this repo |
| **Training data / keys**    | Never public                                | —            | — |

## What this repo is
- Public documentation, policy matrix, schemas, and builder guidance for weights.
- The contract surface that enterprises and AI builders can trust and extend.

## What this repo is not
- A dump of models, weights files, or keys
- A claim of official NVIDIA partnership (early NIM architectural influence only)
- Bridge, cognitive engine, memory store, or routing implementation
- Daemon / internal ops language

## Quick start for builders
```bash
# Policy + schemas only — no private artifacts
git clone https://github.com/tarx-ai/tarx-weights
# Point your runtime at open Enterprise/Gov weights path
# Human/local weights stay under user control
```

## Anti-claims (read carefully)
- No official Palantir or NVIDIA partnership.
- No live Apollo API.
- No exposure of private Supercomputer routing or human weights.
- Complementary open layer only.

## Related public beachheads
- [tarx-palantir](https://github.com/tarx-ai/tarx-palantir)
- [tarx-palantir-connector](https://github.com/tarx-ai/tarx-palantir-connector)
- [tarx-cli](https://github.com/tarx-ai/tarx-cli)

## License
Apache-2.0 for all public policy and schema materials.

---
*Open the contracts. Keep the control plane closed.*
