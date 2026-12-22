![Gonzaleph, the Gonzalez Voynich Alphabet as a font](docs/banner.png)

# Gonzaleph

*The signs of the Voynich manuscript, named by their pen strokes and typed by their shape.*

Gonzaleph is a free font for the script of the Voynich manuscript (Yale University, Beinecke MS 408).
It carries the **Gonzalez Voynich Alphabet (GVA)**: 88 named signs.

Names describe what a sign looks like and nothing else. `Ring-minim` is a ring with a short upright.
No sound, meaning or reading is claimed for any sign.

## Use it

1. Download [`fonts/Gonzaleph.ttf`](fonts/Gonzaleph.ttf) and install it.
2. Choose **Gonzaleph** in your program and type.

In Word, turn off AutoCorrect first (File > Options > Proofing > AutoCorrect Options). It capitalizes the first letter of a line, and capitals here are different signs.

To try it without installing anything, download [`docs/keyboard.html`](docs/keyboard.html) and open it in a browser.

## Typing

Each sign is typed with the key it looks most like. Joined forms are typed as their parts.

| Type | You get |
| --- | --- |
| `o` `a` `9` `8` `4` `i` `n` `r` `l` `m` | the sign that looks like it |
| `e` | the small hook on its own |
| `k` `t` `p` `f` | the four common gallows |
| `cc` | a bench |
| `c'c` | a bench with a plume |
| `ckc` `ctc` `cpc` `cfc` | a gallows on a bench |
| `^k` `^^k` | a gallows raised one step, or two |
| `(` `)` | the two ends of an extended gallows |
| `/` | keeps two signs apart: `cc/k` |

The whole set is in [the paper](docs/gonzalez-voynich-alphabet.pdf) and in [`docs/signs.tsv`](docs/signs.tsv).

## What is here

| File | What it is |
| --- | --- |
| `fonts/Gonzaleph.ttf` | the font |
| `docs/gonzalez-voynich-alphabet.pdf` | the paper: what counts as a sign, the names, the typing rules, every sign |
| `docs/gonzaleph-specimen.pdf` | the specimen |
| `docs/signs.tsv` | symbol, name, family and typing for all 88 signs |
| `docs/keyboard.html` | a typing page, with the keys laid out for this script |

## Changes

- **1.003**, 22 December 2026: the left head of the two-legged gallows is drawn as the pointed head of the `4`, as the
  ink has it; before, it was a round loop. This changes `t`, `p`, `cth`, `cph` and the ten signs built on them.
  No key, join or name changed.
- **1.002**, 20 December 2026: `m`, `r`, `x`, `K` and the signs with an `i` on a bench are redrawn with the stroke that
  `a`, `i`, `n` and `u` share. Two of them are corrected: `iph` and `ifh` now have their lower bar, and the right leg
  stops above the bench. A curled quote (’) types the same sign as `'`. One name changed: `r` was Arch-hook (AH)
  and is now Arch-minim (AM), because its foot is now the Minim. One sign is new:
  Step-step-crook on bench (PPC/W), typed `c^^kc`. No other key changed.
- **1.001**, 20 December 2026: `a`, `i`, `n` and `u`, and the joined `an`, are redrawn with one shared pen stroke.
  No name and no key changed.
- **1.000**, 19 December 2026: first release.

The research behind the alphabet is available on request: vincegonzalez@me.com.

## Licence and citation

The font is under the [SIL Open Font License 1.1](OFL.txt). The documents, tables and images are under
[CC BY 4.0](LICENSE-docs.txt).

If you use the alphabet or the font in academic work, please cite the paper:

> Gonzalez, V. (2026). *The Gonzalez Voynich Alphabet: the signs of Beinecke MS 408, named by their pen
> strokes and typed by their shape* (Version 1.3). F-Keys Creative.
> https://doi.org/10.5281/zenodo.25543739

---

Vince Gonzalez · [F-Keys Creative](https://f-keys.com) · ORCID [0009-0005-3640-014X](https://orcid.org/0009-0005-3640-014X)
