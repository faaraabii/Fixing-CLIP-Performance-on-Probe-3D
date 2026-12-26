# Probe3D's CLIP, revisited

[Probe3D](https://github.com/mbanani/probe3d) runs CLIP's transformer blocks with the image and token axes in the wrong order, so attention mixes images instead of patches.

| Notebook | What it does | Where to run it |
|---|---|---|
| `axis_check.ipynb` | Rebuilds that step, shows the bug on SPair-71k images, and fixes it | Your own computer |
| `matching_scores.ipynb` | Scores the released code, the fix and DINO on SPair-71k, PF-WILLOW and ScanNet | Kaggle, with a GPU and internet on |

For `axis_check.ipynb`:

```
pip install -r requirements.txt
jupyter notebook axis_check.ipynb
```

Both notebooks download the data and models they need. ScanNet has its own [terms of use](http://www.scan-net.org).
