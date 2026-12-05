# Portrait and clothing blend masks

The reported symptom is white portrait/clothing textures after the update. The retained audit measured DDS headers and compared selected payloads. It did not reproduce the symptom in CK3 or establish a universal engine rule.

## Measured transition

The inventory selected DDS files below `gfx/` with `mask` anywhere in the relative path, valid DDS magic, and at least 128 bytes. That selection includes unrelated masks and excludes masks without that word in their path.

| Inventory | Selected DDS files |
|---|---:|
| Archived 1.18 label, contextual comparison only | 1,273 |
| Archived 1.19.0.6 label | 1,260 |
| Installed 1.20.0.2 | 1,282 |

All 1,260 old selected paths exist in the target. Of those, 929 change their declared mip-level count:

| Old levels | New levels | Files |
|---:|---:|---:|
| 11 | 3 | 571 |
| 10 | 2 | 321 |
| 12 | 4 | 20 |
| 1 | 3 | 12 |
| 1 | 4 | 5 |

All 929 changed images are square and their target chains end at 256 by 256. Level counts include the base image: 512-square uses two levels, 1024-square three, and 2048-square four in this group. The observed rule is not "two mipmaps for every mask" or "generate a full chain".

Of 912 shortened chains, 910 retain byte-identical compared payloads for the kept levels. Two also change retained pixel data. Seventeen inputs gain levels, so truncation cannot implement the whole transition. The retained comparison is byte evidence, not full validation of every DDS resource layout.

Another 191 shared files retain full chains. Examples include `gfx/coat_of_arms/coa_mask_texture.dds` (256-square, DXT1, nine levels) and `gfx/coat_of_arms/colored_emblems/ce_circle_mask.dds` (256-square, DXT5, nine levels). A filename containing `mask` is not an applicability rule.

## Determine applicability

1. Trace the mod texture to its portrait accessory, material, or other consumer. Prefer the exact target counterpart or a target asset with the same consumer contract.
2. Inspect width, height, format, resource kind, declared levels, and actual per-level payload. A header count alone does not prove that a chain is present or valid.
3. Compare old and target assets. Record whether the target trims levels, adds levels, changes pixels, or keeps a full chain. Apply only the operation supported by that evidence.
4. Leave unknown consumers, unsupported formats, malformed payloads, arrays, cubemaps, and untested dimensions unresolved until their contract is established. Do not force non-square or smaller textures through the square stop-at-256 pattern.

Changed files concentrate in portrait accessory textures and portrait clothes/headgear. Their recorded formats include 920 DXT5, three RGB32, and six DX10:98 headers. This is an inventory result, not a claim that an available converter supports each format or resource kind.

## Prepare and validate a repair

For a supported simple resource that only needs fewer levels, prefer a lossless operation that retains the existing compressed blocks and updates the mip count, flags, caps, and payload consistently. Do not decode and recompress merely to remove a tail. Do not change only the header while leaving an inconsistent resource.

When levels must be added, generate the missing data using a tool that supports the actual format and required count. Inspect mask channels and the resulting low-resolution levels. Keep format and channel semantics unless the target provides evidence for changing them.

The inspected Toolkit encoder can generate explicit level counts for BC1, BC3, and BGRA8. That capability is not a general lossless DDS transformer. Check the installed tool's actual contract before choosing it. No general Crozier mask-repair command was implemented by the research.

After writing a candidate, parse it again, check dimensions and level boundaries, inspect retained bytes for a lossless trim, and preview the stored levels. Then load the affected accessory on a character in 1.20.0.2 and inspect it at useful portrait distances. Read fresh graphics errors. A valid DDS header or a successful image preview does not prove that CK3 renders the mask correctly.

Keep the runtime conclusion narrow: the stop-at-256 pattern is strong source evidence for the measured group. Its causal connection to the reported white-texture failure remains untested by this research.
