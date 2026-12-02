<a href="https://ninerishav.github.io/ANCHOR/"><img src="docs/assets/wacv2027.png" align="right" alt="WACV 2027 — Orlando, Florida, January 4–8, 2027" width="200"></a>

# ANCHOR

**Adaptive Non-parametric Continual Hyperspherical Open-set Recognition for Home-Robot Object Recognition**

Rishav Kumar · Darshita Jain · Anima Majumder — TCS Research, Bengaluru
WACV 2027

**[Project page](https://ninerishav.github.io/ANCHOR/)** · **[Paper (PDF)](docs/anchor-wacv2027.pdf)** · **[Supplementary (PDF)](docs/anchor-wacv2027-supp.pdf)**

<p align="center">
  <img src="docs/assets/anchor-architecture.png" alt="ANCHOR: classification in an aligned feature space, unknown-object rejection in the raw feature space, with prototypes anchored across episodes." width="900">
</p>

## Summary

A home robot has to keep learning new objects, reject objects it was never taught, and recognize
objects in a different setting from where it learned them — all at once. Methods that solve each of
these alone undo one another when combined: aligning the robot's view to the training images pulls
unknown objects into the known region, and adapting the network online causes forgetting.

ANCHOR works on a frozen backbone and never back-propagates on the robot's stream. It classifies in a
domain-aligned feature space but decides “unknown” in the raw feature space, so alignment cannot
corrupt the rejection boundary. Class prototypes adapt through a closed-form von Mises–Fisher update
that keeps them anchored to their source direction.

On COSDA-HR, ANCHOR reaches an H-Score of 63.58 with DINOv2-B (64.57 with DINOv3-B/16) and is the
only method evaluated with positive backward transfer, on both transformer and CNN backbones. On a
constructed CORe50 protocol it again leads on H-Score. Results, dataset
examples and per-episode behaviour are on the [project page](https://ninerishav.github.io/ANCHOR/).

## Citation

```bibtex
@inproceedings{kumar2027anchor,
  title     = {ANCHOR: Adaptive Non-parametric Continual Hyperspherical
               Open-set Recognition for Home-Robot Object Recognition},
  author    = {Kumar, Rishav and Jain, Darshita and Majumder, Anima},
  booktitle = {Proceedings of the IEEE/CVF Winter Conference on
               Applications of Computer Vision (WACV)},
  year      = {2027}
}
```

---

<sub>Images on the project page come from COSDA-HR (Kishida et al., WACV 2021) and CORe50 (Lomonaco &amp;
Maltoni, CoRL 2017; [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)).</sub>
