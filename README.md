<h1 align="center">Blind Drift</h1>

<h3 align="center">Visual Token Compression Pushes Video-LLMs<br>Toward Answering Without Seeing</h3>

<p align="center">
  <strong>Kanghee&nbsp;Lee</strong> &nbsp;·&nbsp;
  <strong>JaeHyeong&nbsp;Bae</strong> &nbsp;·&nbsp;
  <strong>Seungmin&nbsp;Park</strong> &nbsp;·&nbsp;
  <strong>Seungjin&nbsp;Jung</strong><sup>†</sup> &nbsp;·&nbsp;
  <strong>Jongwon&nbsp;Choi</strong><sup>†</sup>
  <br>
  Chung-Ang University, Republic of Korea
  <br>
  <sub>† Corresponding authors</sub>
</p>

<p align="center">
  <a href="#blind-drift-1"><strong>Blind&nbsp;Drift</strong></a> &nbsp;·&nbsp;
  <a href="#v-sense"><strong>V-Sense</strong></a> &nbsp;·&nbsp;
  <a href="#mustsee"><strong>MustSee&nbsp;results</strong></a>
</p>

## Blind Drift

**Can a Video-LLM still get the answer right after discarding key visual evidence?** In Figure 1, the model correctly identifies “Panda” as the missing animal in all three cases. The previous compressor discards key tokens showing the hawk, lizard, and snake, yet the answer stays the same.

<p align="center">
  <a href="./figure1.png"><img src="./figure1.png" width="540" alt="The model answers Panda in all three cases. The previous compressor discards key visual tokens for the animals that appear, while V-Sense retains them."></a>
  <br>
  <sub><strong>Figure 1.</strong> V-Sense retains the key tokens that the previous compressor discards. &nbsp; <a href="./figure1.png">Full resolution ↗</a></sub>
</p>

**What changes inside the model?** We compare the same Video-LLM with all visual tokens (**Full**) and without video (**Blind**). Figure 2 shows what happens as OTT-Vid retains fewer tokens on Video-MME. Across all 28 decoder layers, the hidden representations move closer to Blind.

<p align="center">
  <a href="./figure2.png"><img src="./figure2.png" width="700" alt="Layer-wise cosine distance to Blind on Video-MME. The Full curve is highest, followed by OTT-Vid at 50%, 30%, and 10% token retention."></a>
  <br>
  <sub><strong>Figure 2.</strong> Lower cosine distance means the representation is closer to Blind. &nbsp; <a href="./figure2.png">Full resolution ↗</a></sub>
</p>

We call this phenomenon **Blind Drift**. As compression removes visual tokens, the model’s predictions and hidden representations tend to move toward those of the same model without video.

**Why can overall accuracy hide this shift?** Gains on questions that Blind answers correctly can offset losses on questions where video helped. Figure 3 compares compression methods on Video-MME. The gaps between methods are small across all questions (a), widen on questions Blind gets wrong (b), and are largest when Full is correct and Blind is wrong (c).

<p align="center">
  <a href="./figure3.png"><img src="./figure3.png" width="800" alt="Video-MME accuracy drops at 30%, 20%, and 10% token retention. The largest drops occur on questions that Full answers correctly and Blind gets wrong. V-Sense has the smallest drop at each retention ratio."></a>
  <br>
  <sub><strong>Figure 3.</strong> V-Sense preserves more of the correct answers that depend on video. &nbsp; <a href="./figure3.png">Full resolution ↗</a></sub>
</p>

## V-Sense

To reduce Blind Drift, **V-Sense** learns which visual tokens most strongly influence the full model’s answer to each question. The selector uses **less than 1%** of the full model’s prefill FLOPs.

<p align="center">
  <a href="./figure5.png"><img src="./figure5.png" width="100%" alt="V-Sense selects tokens before the frozen Video-LLM runs. Training proceeds from visual sensitivity extraction through warm start, head pruning, and retraining."></a>
  <br>
  <sub><strong>Figure 5.</strong> Inference (a) and the three stages of training (b–d). &nbsp; <a href="./figure5.png">Full resolution ↗</a></sub>
</p>

- **Training.** We measure how sensitive the full model’s answer is to each visual token using gradients with respect to attention biases. The selector learns to rank tokens both across the video and within each temporal segment.
- **Inference.** V-Sense scores tokens in one pass and keeps the highest-ranked tokens in each segment. It needs no gradients or attention maps from the Video-LLM.

## MustSee

To test whether compression preserves the benefit of seeing the video, **MustSee** keeps only questions a reference model answers correctly with video and incorrectly from text alone. At **10% token retention**, V-Sense improves accuracy on the Video-MME subset by **4.39 percentage points** over the strongest prior methods.

<p align="center"><strong>MustSee accuracy (%)</strong> &nbsp;·&nbsp; Qwen2.5-VL-7B &nbsp;·&nbsp; 10% retention</p>

<div align="center">

| Method | MVBench | Video-MME | LongVideoBench | MLVU |
|:---|---:|---:|---:|---:|
| HoliTom | 70.70 | 57.61 | 57.62 | 62.45 |
| FastVID | 70.65 | 55.30 | 57.88 | 59.87 |
| FlashVID | 71.08 | 59.07 | 59.17 | 61.54 |
| UniComp | 69.35 | 57.37 | 57.62 | 58.20 |
| OTT-Vid | 71.24 | 59.07 | 57.11 | 61.76 |
| **V-Sense** | **72.10** | **63.46** | **60.21** | **64.78** |

</div>

<p align="center"><sub>32 frames for MVBench and Video-MME &nbsp;·&nbsp; 64 frames for LongVideoBench and MLVU</sub></p>

---

<p align="center"><sub>Code and benchmark files are not yet available in this repository.</sub></p>
