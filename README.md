# Ines and the Left-Ear Notch

[![One Formula, Same Face Wins](https://make.fun/badge/u-jackxyz72-one-formula-same-face-a-reusable-ai-image-78448631.svg)](https://make.fun/bounty/u-jackxyz72-one-formula-same-face-a-reusable-ai-image-78448631)
[![Rank](https://make.fun/badge/u-jackxyz72-one-formula-same-face-a-reusable-ai-image-78448631/hanifestore/ines-left-ear-notch/rank.svg)](https://make.fun/bounty/u-jackxyz72-one-formula-same-face-a-reusable-ai-image-78448631)
[![Reward](https://make.fun/badge/u-jackxyz72-one-formula-same-face-a-reusable-ai-image-78448631/hanifestore/ines-left-ear-notch/reward.svg)](https://make.fun/bounty/u-jackxyz72-one-formula-same-face-a-reusable-ai-image-78448631)

Entry for the make.fun bounty [One Formula, Same Face: A Reusable AI
Image Recipe](https://make.fun/bounty/u-jackxyz72-one-formula-same-face-a-reusable-ai-image-78448631) on
[make.fun](https://make.fun).

```
ANCHORx3 Ines Halvorsen:FACE+LIGHT verbatim,slots move.
LIGHT:35mm film,grain;#1E3A3A #C96F3B #E8DCC8 #7A1F1F;key 10 o'clock 3200K,rim 4,contrast 4:1.
FACE+{POSE=3/4 stand}{WARDROBE=rust coat}{CAMERA=85mm f/2.8}{SCENE=rain tram}+LIGHT;neg:beauty filter,extra fingers.Swap FACE=new character.
1)Ines 41,long oval,grey eyes 1.0w apart,flat brows,hook nose,thin top lip,pored olive skin,widow's peak,3mm left-ear notch,black bob;stand,rust coat,rain tram,85mm f/2.8.
2)Ines 41,long oval,grey eyes 1.0w apart,flat brows,hook nose,thin top lip,pored olive skin,widow's peak,3mm left-ear notch,black bob;sit laughing,green silk,night market,50mm f/4.
3)Ines 41,long oval,grey eyes 1.0w apart,flat brows,hook nose,thin top lip,pored olive skin,widow's peak,3mm left-ear notch,black bob;close 3/4,bare shoulders,steam mirror,100mm f/2.
QC:eye gap .9-1.1 widths;notch left only;nose shadow right-down;palette dE<=6;5 fingers;even grain,no plastic.Fail:seed only;2nd face-ref .75->.85;never edit FACE/LIGHT.
```

The mechanism is ANCHORx3: Ines Halvorsen's face is one 131-character
string — age, long oval, grey eyes one eye-width apart, flat brows,
hook nose, thin top lip, pored olive skin, widow's peak, a 3mm notch
in her left ear, black bob — pasted verbatim into three scenes that
change only pose, wardrobe, scene and camera. The light is pinned the
same way (35mm film grain, four palette hexes, key at 10 o'clock and
3200K, rim at 4, 4:1 contrast), the template names its four slots with
defaults, and the QC line gives six pass/fail checks with a rerun rule
that forbids editing the anchor to fix a drifted render. Swap the FACE
string and the same formula carries a different character.

`main.ts` (Node 22+, no dependencies) writes the formula to
`/output/entry.txt` (or `$MAKEFUN_OUTPUT_DIR/entry.txt`), after
self-checking the gate (UTF-8, 1–1000 characters, no links), that the
anchor appears exactly three times, that all four slots are present,
and that the palette carries at least three hexes. It then reads the
file back and verifies it byte-for-byte.

Run it with:

```sh
node main.ts
```
