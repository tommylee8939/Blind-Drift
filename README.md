# Blind Drift: Visual Token Compression Pushes Video-LLMs Toward Answering Without Seeing

Kanghee Lee, JaeHyeong Bae, Seungmin Park, Seungjin Jung†, Jongwon Choi†  
Chung-Ang University, Republic of Korea  
† Corresponding authors

**Can a Video-LLM still answer correctly after compression removes the visual evidence for its answer?**

In Figure 1, the model correctly identifies “Panda” as the missing animal under all three input conditions. The previous compressor discards key visual tokens showing the other animals. V-Sense retains them. Answer accuracy alone cannot distinguish these outcomes.

<p align="center">
  <img src="./figure1.png" width="720" alt="Figure 1. Full-video input, a previous compressor, and V-Sense all yield answer A, Panda. V-Sense preserves key tokens showing the animals that appear in the video.">
</p>

## Findings and contributions

- **Blind Drift.** As compression removes visual tokens, a Video-LLM’s predictions and hidden representations tend to move closer to those of the same model evaluated without video. Overall accuracy can remain nearly unchanged when gains on questions the model can answer from text alone offset losses on questions where video helped.
- **V-Sense.** We measure how sensitive the full model’s answer is to each visual token and train a lightweight, question-aware selector to predict this sensitivity. At inference, V-Sense selects tokens without computing gradients or extracting attention maps.
- **MustSee.** This benchmark draws from existing video QA datasets. It retains questions that a reference model answers correctly with video and incorrectly from text alone.

## Release status

This repository currently contains the project overview and Figure 1. Code and benchmark files have not yet been released here.
