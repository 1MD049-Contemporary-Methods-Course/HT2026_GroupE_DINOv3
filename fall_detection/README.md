# Fall detection and anticipation with V-JEPA 2

Detects falls in video and tries to see them coming, using a frozen V-JEPA 2 video model with three small heads on top. Trained on Kaggle, runs live on a laptop.

| head | question | how |
|---|---|---|
| **NOW** | What happened in the last 2 s? `normal` / `falling` / `fallen` | attention head on V-JEPA features of 2 s of real video |
| **WARN** | Will a fall start within the next 1.5 s? | separate head, trained on the second *before* falls |
| **NEXT** | Does the near future look like a fall? | NOW head reading 1 s of real video + 1 s **imagined by V-JEPA's predictor** (no extra training) |
 

## Demo 
<p align="center"><img src="figures/falling1_annotated.gif" width="400" alt="fall detected in my own recording"></p>

<p align="center"><img src="figures/sitting_annotated.gif" width="400" alt="fall detected in my own recording"></p>

Red banner = **FALL DETECTED** (NOW above 0.6), orange = **WARNING** (WARN above 0.5 or NEXT above 0.6). The text at the bottom shows the NOW class, NEXT P(fall) and WARN for every frame.

# How it works
1. **Video in.** Frames are sampled at **8 fps** and squashed to **256×256** (whole frame, no crop).
2. **Frozen V-JEPA 2** (`facebook/vjepa2-vitl-fpc64-256`, ViT-L) turns each 2-frame step into 16×16 patch tokens. These are averaged to 8×8 per step to keep the heads small.
3. **Sliding windows.** NOW reads a **2 s window (16 frames)**; WARN and NEXT start from the last **1 s (8 frames)**. Live, the window slides with the incoming video.
4. **Heads.** Each head is an attentive probe: one learned query attends over all tokens, plus a learned time-step embedding so it knows the order of events (falling down vs getting up). Only the heads are trained; V-JEPA stays frozen.
5. **NEXT.** V-JEPA's predictor fills in the latent features of the next ~1 s from the real second, and the NOW head checks whether that imagined clip looks like a fall.
 
**Labelling choices**
- A 2 s window counts as `falling` only if it contains the **whole fall** (or at least 0.8 s of a longer one). Windows that only touch a fall are skipped, so the class stays clean.
- **Sitting down and lying down on purpose count as `normal`**, so going down is not automatically an alarm.
- WARN positives are 1 s windows ending 0–1.5 s **before** a fall starts. Windows 1.5–2 s before are skipped as ambiguous.


## Results


### NOW head, test clips from people never seen in training
 
![NOW head confusion matrix](figures/confusion_now.png)
 
*Rows = true class, columns = predicted class.*
 
### FallVision
 
![FallVision results](figures/fallvision_results.png)
 
*Top left: catch rate vs false-alarm rate (ROC). Top right: what happens when the alarm threshold moves. Bottom left: highest P(fall) per video. Bottom right: NOW, NEXT and WARN around the fall start.*
 
### V-JEPA vs YOLO pose

![V-JEPA vs YOLO pose](figures/vjepa_vs_yolo.png)
 
*Share of falls caught and of no-fall videos with a false alarm, per dataset. Baseline: YOLO pose + hand-written rules (fast hip drop + body turned horizontal), scored the same way on the same videos.*
 
## Repository
 
```
fall_detection_kaggle.ipynb     training on Kaggle -> fall_model.zip
evaluate_fall_model.ipynb    evaluation on UR Fall test, FallVision test, my own videos, YOLO comparison
figures/                        GIFs of my own videos and result plots
```

## Usage

**Train** (Kaggle, GPU, Internet on): run `fall_detection_kaggle.ipynb`, then download `fall_model.zip` from the Output panel and unzip it into `fall_model/`.
 
**Evaluate**: put your own videos in `my_videos/` (optional `labels.csv` with `file,fall_start,fall_end` in seconds) and run `evaluate_fall_model.ipynb`.
 

## Datasets

The model was trained and evaluated on the following datasets. No dataset videos or frames are redistributed in this repository; the figures show results only, and the GIFs are from my own recordings.

- **UR Fall Detection Dataset**: B. Kwolek, M. Kepski, *Human fall detection on embedded platform using depth maps and wireless accelerometer*, Computer Methods and Programs in Biomedicine 117(3), 2014. Licence: CC BY-NC-SA 4.0. http://fenix.ur.edu.pl/~mkepski/ds/uf.html
- **OmniFall** (staged lab datasets incl. GMDCSA24, CAUCAFall, EDF, OCCU, Le2i, MCFD; the synthetic set; OOPS as in-the-wild test set). Licence: CC BY-NC(-SA). Cite as described on https://huggingface.co/datasets/simplexsigil2/omnifall
- **FallVision**: N. N. Rahman et al., *FallVision: A benchmark video dataset for fall detection*, Data in Brief, 2025. Harvard Dataverse.

Model backbone: V-JEPA 2 (Meta, `facebook/vjepa2-vitl-fpc64-256`), frozen.