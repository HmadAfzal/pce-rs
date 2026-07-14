# pCE-RS

Partial cross-entropy loss for point-supervised remote sensing segmentation.

## What this is

Standard segmentation training needs a full pixel mask for every image. This project trains a segmentation model using only sparse point labels instead, a small number of labeled pixels per image, with everything else left unlabeled. This is done by implementing a partial cross-entropy (pCE) loss that only computes loss over the labeled pixels.

Two experiments are included:
- Effect of the number of labeled points per image (10 / 50 / 200)
- Effect of point sampling strategy (uniform random vs. class-stratified)

Full write-up, hypotheses, and results are in `pce_rs_report.pdf`.

## Dataset

[LandCover.ai](https://landcover.ai.linuxpolska.com/) — aerial imagery with full pixel masks across 5 classes (background, building, woodland, water, road). Not included in this repo due to size.

To reproduce:
1. Download the dataset from the link above.
2. Run the dataset's `split.py` to tile the images into 512x512 patches.
3. Place the resulting `output/` folder and `train.txt` / `val.txt` / `test.txt` in a `data/` folder at the repo root (or update the paths at the top of the notebook).

Point labels are not part of the dataset, they are simulated from the full masks inside the notebook.

## Running

```
pip install -r requirements.txt
jupyter notebook pce_rs.ipynb
```

Run the cells top to bottom. GPU recommended; the experiments were run on a Kaggle GPU notebook.

## Files

- `pce_rs.ipynb` — full implementation: point simulation, pCE loss, model, training, experiments
- `pce_rs_report.docx` — method, experiment hypotheses/process, and results
- `requirements.txt` — dependencies