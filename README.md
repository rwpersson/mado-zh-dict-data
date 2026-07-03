# mado-zh-dict-data

Chinese (pinyin) conversion dictionary data for **Mado Browser**'s VR keyboard, distributed as an
optional on-demand download (the app fetches it when the user enables Chinese pinyin→hanzi input and
can remove it to reclaim storage).

## What this is

`mado-zh-dict.txt` (a GitHub **Release** asset) is a compact, frequency-sorted
`reading⇥candidate1⇥candidate2…` lookup (reading = toneless pinyin with syllable spaces removed,
e.g. `nihao`), built from the [rime-ice](https://github.com/iDvel/rime-ice) Chinese dictionaries via
`tools/build_zh_dict.py` in the Mado repo.

This repository contains **only** derived dictionary data and its license/attribution — no
application source code.

## License / attribution

Derived from **[rime-ice](https://github.com/iDvel/rime-ice)** (雾凇拼音), which is licensed under the
**GNU General Public License v3.0 (only)**. As a work derived from GPL-3.0 data, this dictionary data
is likewise distributed under **GPL-3.0-only**; the upstream license text is preserved here as
`RIME-ICE-LICENSE`. rime-ice in turn credits sources including CC-CEDICT and the Android Open Source
Project pinyin data.
