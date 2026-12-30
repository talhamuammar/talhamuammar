<a href="https://giphy.com/gifs/gameofthrones-hbo-game-of-thrones-got-5AwCyy95m32mJGMMVvq"><img align="right" width="340" src="https://media.giphy.com/media/5AwCyy95m32mJGMMVvq/giphy-downsized.gif" alt="A direwolf crossing the snow beyond the Wall, from Game of Thrones"></a>

# Talha Muammar

I'm a computer science undergraduate at North South University in Dhaka, and most of my time goes into **deep learning**: computer vision, language models, and what happens inside a network when something breaks.

Lately I've been switching off parts of trained networks and measuring what they can still do.

House Stark, if anyone asks.

<br clear="right">

## What the metric says, and what I'd rather know

```diff
@@ deep learning @@
- the loss is still going down
+ is it learning, or memorising?
@@ computer vision @@
- top-1 prediction: correct
+ what in the image did it need?
@@ natural language processing @@
- the next word sounds right
+ does it know, or just sound right?
@@ reasoning @@
- final answer: correct
+ does every step hold up?
@@ robustness @@
- 30% of channels gone: 20.9% accuracy
+ is that lost, or out of reach?
```

I went after that last one properly.

## NeuroResilience

**How resilient are neural networks when parts of their architecture fail, and to what extent can they recover?**

An independent study. I trained a CNN, a ResNet-18 and a small Vision Transformer from scratch on CIFAR-10, then masked up to 90% of their channels or neurons, chosen at random or by how active they were.

With 30% of its channels gone, the ResNet-18 falls from 93.0% to 20.9% accuracy and looks finished. Re-estimate its BatchNorm statistics, without touching a single learned weight, and it climbs back to 83.3%. Most of that drop came from statistics describing a network that no longer existed.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/resnet-recalibration-dark.svg">
  <img width="600" src="assets/resnet-recalibration-light.svg" alt="Line chart of ResNet-18 test accuracy against the share of channels masked. At 30% masked, accuracy is 20.9% with stored BatchNorm statistics and 83.3% after recalibration. The gap closes under heavy damage.">
</picture>

<sub>ResNet-18 test accuracy (%), averaged over three training seeds and five random masks. Plotted from the study's <a href="https://github.com/talhamuammar/neuro-resilience/blob/main/results/summary.json">published results</a>.</sub>

Five epochs of fine-tuning, with the damage left in place, win back 94 to 98.5% of the lost accuracy in the CNN and the ResNet. The limits, including why this doesn't rank the three architectures, are in the paper.

**[Code and results](https://github.com/talhamuammar/neuro-resilience)** &nbsp;·&nbsp; **[Paper (PDF)](https://github.com/talhamuammar/neuro-resilience/blob/main/paper/neuroresilience.pdf)**

## Tools

<p>
  <img src="assets/icons/python.svg" height="40" alt="Python" title="Python">&nbsp;&nbsp;&nbsp;
  <img src="assets/icons/pytorch.svg" height="40" alt="PyTorch" title="PyTorch">&nbsp;&nbsp;&nbsp;
  <img src="assets/icons/cuda.svg" height="40" alt="NVIDIA CUDA" title="NVIDIA CUDA">&nbsp;&nbsp;&nbsp;
  <img src="assets/icons/huggingface.svg" height="40" alt="Hugging Face" title="Hugging Face">&nbsp;&nbsp;&nbsp;
  <img src="assets/icons/opencv.svg" height="40" alt="OpenCV" title="OpenCV">&nbsp;&nbsp;&nbsp;
  <picture><source media="(prefers-color-scheme: dark)" srcset="assets/icons/scikitlearn-dark.svg"><img src="assets/icons/scikitlearn.svg" height="40" alt="scikit-learn" title="scikit-learn"></picture>
</p>
<p>
  <img src="assets/icons/numpy.svg" height="26" alt="NumPy" title="NumPy">&nbsp;&nbsp;&nbsp;
  <picture><source media="(prefers-color-scheme: dark)" srcset="assets/icons/pandas-dark.svg"><img src="assets/icons/pandas.svg" height="26" alt="pandas" title="pandas"></picture>&nbsp;&nbsp;&nbsp;
  <img src="assets/icons/jupyter.svg" height="26" alt="Jupyter" title="Jupyter">&nbsp;&nbsp;&nbsp;
  <img src="assets/icons/kaggle.svg" height="26" alt="Kaggle" title="Kaggle">&nbsp;&nbsp;&nbsp;
  <img src="assets/icons/googlecolab.svg" height="26" alt="Google Colab" title="Google Colab">&nbsp;&nbsp;&nbsp;
  <img src="assets/icons/git.svg" height="26" alt="Git" title="Git">&nbsp;&nbsp;&nbsp;
  <img src="assets/icons/cplusplus.svg" height="26" alt="C++" title="C++">&nbsp;&nbsp;&nbsp;
  <img src="assets/icons/typescript.svg" height="26" alt="TypeScript" title="TypeScript">
</p>

## Side quests

**[REACTOR](https://github.com/talhamuammar/reactor)** &nbsp;<sub>C++23, Linux</sub><br>
Giving every task its own process contains crashes, but creating processes is slow. REACTOR keeps workers alive and recycles them: it scales their number with demand, passes input through shared memory, resets state between tasks, and hands idle memory back to the kernel.

**[CommonGround](https://github.com/talhamuammar/common-ground)** &nbsp;<sub>Next.js, NestJS, TypeScript, PostgreSQL</sub><br>
A social network built end to end. Follows, friendships, threaded comments and reactions are modelled as relations in Postgres, behind a modular API that handles authentication, image posts and notifications.

<br>

<p align="center"><i>The North remembers.</i><br><sub>So does a ResNet, if you recalibrate it.</sub></p>

<p align="right"><sub><a href="assets/CREDITS.md">Image credits</a></sub></p>
