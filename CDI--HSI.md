You may use the normal `L:HSI CDI*` SimVars to animate your CDI or HSI. However, `L:HSI TF FLAGS` always appears to be `1` when in GPS mode and the KLN may send FROM when in OBS mode. In order to properly animate the to/from flag when in GPS mode, please use `L:KLN90B_HSI_TF_FLAGS`.

The values are:
- 0: Flagged
- 1: TO
- 2: FROM