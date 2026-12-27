# Probe3D's CLIP improved


[Probe3D](https://github.com/mbanani/probe3d) runs CLIP's transformer blocks with the image and token axes in the wrong order, so attention mixes images instead of patches.

| Notebook | What it does | Where to run it |
|---|---|---|
| `axis_check.ipynb` | Rebuilds that step, shows the bug on SPair-71k images, and fixes it | Your own computer |
| `matching_scores.ipynb` | Scores the released code, the fix and DINO on SPair-71k, PF-WILLOW and ScanNet | Kaggle, with a GPU and internet on |
| `depth_normals.ipynb` | Trains Probe3D's depth and surface normals probes on NAVI for the same three models | Kaggle, with two T4 GPUs and internet on |

For `axis_check.ipynb`:

```
pip install -r requirements.txt
jupyter notebook axis_check.ipynb
```

## Results

OpenAI CLIP ViT-B/16 and DINO ViT-B/16, in %.

| Test | Released code | Fixed | DINO |
|---|---|---|---|
| SPair-71k matching | 4.9 | 28.2 | 28.5 |
| PF-WILLOW matching | 9.2 | 37.4 | 41.3 |
| ScanNet matching | 7.5 | 14.0 | 27.7 |
| NAVI depth (rescaled score) | 32.4 | 51.8 | 55.4 |
| NAVI surface normals | 12.1 | 27.4 | 30.8 |

The NAVI scores are averages of three training runs. The depth row rescales each prediction to fit the true depth. The paper appears to print the plain score, where these runs get 23.3 (released), 41.3 (fixed) and 44.5 (DINO), against 24.95 and 56.62 in the paper. So the runs do not reproduce all of the paper's NAVI scores. Each scoring notebook gives the details.

The notebooks download the data and models they need. ScanNet has its own [terms of use](http://www.scan-net.org).
