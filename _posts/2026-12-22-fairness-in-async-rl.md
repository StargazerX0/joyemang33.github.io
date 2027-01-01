---
layout: post
title: "Fairness, Fairness and More Fairness in LLM Async RL"
date: 2026-12-22
author: "Qiuyang Mang*, Kunjun Li*"
affiliations: "UC Berkeley · * Equal contribution"
description: In asynchronous RL for LLM post-training, buffer scheduling often matters as much as the off-policy loss—shaping the effective trajectory distribution, staleness, and optimization bias. We show why fairness both between workloads and within workloads is essential.
tags: [reinforcement-learning, async-RL, post-training, fairness]
categories: research
thumbnail: assets/img/blog/fairness-async-rl/fig4-workload-fairness.svg
og_image: https://joyemang33.github.io/assets/img/blog/fairness-async-rl/fig4-workload-fairness.svg
related_posts: false
published: true
toc:
  sidebar: left
---

<style>
  .lang-pill-group {
    display: inline-flex;
    align-items: center;
    padding: 2px;
    margin: 0 0 1.4rem;
    border: 1px solid var(--global-divider-color, #dcdcdc);
    border-radius: 6px;
    background: transparent;
  }
  .lang-btn {
    border: none;
    background: transparent;
    color: var(--global-text-color-light, #666);
    padding: 0.2rem 0.7rem;
    font-size: 0.82rem;
    line-height: 1.4;
    font-family: inherit;
    font-weight: 400;
    border-radius: 4px;
    cursor: pointer;
    transition: background-color 0.15s ease, color 0.15s ease;
  }
  .lang-btn.active {
    background: var(--global-text-color, #222);
    color: var(--global-bg-color, #fff);
    font-weight: 500;
  }
  .lang-btn:not(.active):hover {
    color: var(--global-text-color, #222);
  }
  #markdown-content[data-lang="en"] .lang-zh,
  #markdown-content:not([data-lang]) .lang-zh {
    display: none;
  }
  #markdown-content[data-lang="zh"] .lang-en {
    display: none;
  }
  .fairness-figure {
    margin: 1.75rem auto;
    text-align: center;
  }
  .fairness-figure img {
    max-width: 100%;
    width: 740px;
    height: auto;
    display: block;
    margin: 0 auto;
    border-radius: 8px;
    background: #ffffff;
    border: 1px solid var(--global-divider-color, #ececec);
    padding: 0.35rem;
  }
  .fairness-figure figcaption {
    margin-top: 0.55rem;
    font-size: 0.88rem;
    color: var(--global-text-color-light, #666);
  }
  .fig-pair-legend {
    display: flex;
    flex-wrap: wrap;
    align-items: center;
    justify-content: center;
    gap: 0.45rem 1.25rem;
    margin: 1.35rem 0 0.65rem;
    padding: 0.25rem 0.5rem;
    background: var(--global-bg-color, transparent);
    border: none;
    font-size: 0.84rem;
    color: var(--global-text-color, #2a272a);
  }
  .fig-pair-legend .leg-item {
    display: inline-flex;
    align-items: center;
    gap: 0.42rem;
    white-space: nowrap;
  }
  .fig-pair-legend .leg-ours {
    color: #B8005F;
    font-weight: 600;
  }
  .fig-pair-legend .leg-line {
    display: inline-block;
    width: 18px;
    height: 0;
    border-top: 2px solid currentColor;
    border-radius: 1px;
  }
  .fig-pair-legend .leg-line.thick {
    border-top-width: 2.6px;
  }
  .fig-pair-legend .leg-line.dashed {
    border-top-style: dashed;
  }
  .fig-pair-legend .leg-sep {
    color: rgba(127, 127, 127, 0.45);
    user-select: none;
  }
  .fig-pair-legend .leg-shape {
    color: #59565a;
    font-size: 0.8rem;
  }
  .fairness-fig-pair {
    display: grid;
    grid-template-columns: repeat(2, minmax(0, 1fr));
    gap: 1rem;
    margin: 0 0 1.45rem;
    align-items: start;
  }
  @media (max-width: 680px) {
    .fairness-fig-pair {
      grid-template-columns: 1fr;
    }
  }
  .fairness-fig-pair .fairness-figure {
    margin: 0;
  }
  .fairness-fig-pair .fairness-figure img {
    width: 100%;
    border-radius: 10px;
    padding: 0.35rem 0.2rem;
    box-shadow: 0 1px 4px rgba(0, 0, 0, 0.03);
  }
  .fairness-fig-pair .fairness-figure figcaption {
    margin-top: 0.55rem;
    font-size: 0.84rem;
    line-height: 1.48;
  }
  .exp-table-card {
    width: 95%;
    margin: 1.25rem auto 1.55rem;
    overflow-x: auto;
    background: transparent;
    border: none;
    box-shadow: none;
  }
  .exp-table {
    width: 100%;
    border-collapse: collapse;
    font-size: 0.85rem;
    line-height: 1.4;
    font-variant-numeric: tabular-nums;
    border-top: 1.5px solid var(--global-text-color, #1b191b);
    border-bottom: 1.5px solid var(--global-text-color, #1b191b);
    margin: 0;
  }
  .exp-table th,
  .exp-table td {
    border: none;
    border-bottom: 1px solid rgba(127, 127, 127, 0.14);
    padding: 0.45rem 0.45rem;
    vertical-align: middle;
    text-align: left;
    font-size: 0.85rem;
    font-weight: 400;
    color: var(--global-text-color, #1b191b);
  }
  .exp-table td strong {
    font-weight: 700;
    color: var(--global-text-color, #1b191b);
  }
  .exp-table thead th {
    border-bottom: 1px solid var(--global-text-color, #1b191b);
    font-weight: 600;
    color: var(--global-text-color, #1b191b);
    padding: 0.5rem 0.45rem;
    line-height: 1.25;
  }
  .exp-table tbody tr:last-child td {
    border-bottom: none;
  }
  .exp-table tr.midrule td {
    border-top: 1px solid rgba(127, 127, 127, 0.35);
  }
  .exp-table tr.row-summary td {
    background: rgba(127, 127, 127, 0.05);
    font-weight: 400;
    color: var(--global-text-color, #1b191b);
  }
  .exp-table tr.row-summary td:first-child {
    font-weight: 600;
    color: var(--global-text-color, #1b191b);
  }
  .exp-table th.num,
  .exp-table td.num {
    text-align: right;
    white-space: nowrap;
  }
  .exp-table td.nowrap,
  .exp-table th.nowrap {
    white-space: nowrap;
  }
  .exp-table th.col-ours {
    color: #B8005F;
    background: rgba(184, 0, 95, 0.05);
  }
  .exp-table td.col-ours {
    background: rgba(184, 0, 95, 0.045);
  }
  .exp-table tr.row-summary td.col-ours {
    background: rgba(184, 0, 95, 0.09);
  }
  .exp-table .muted-note {
    color: var(--global-text-color-light, #666);
    font-size: 0.8rem;
  }
  .exp-table-caption {
    margin: 0.45rem 0 0;
    font-size: 0.84rem;
    color: var(--global-text-color-light, #666);
    text-align: center;
  }
  .takeaway-box {
    padding: 0.85rem 1.15rem;
    border-left: 3.5px solid #B8005F;
    background: rgba(184, 0, 95, 0.045);
    border-radius: 0 8px 8px 0;
    margin: 1.25rem 0 1.45rem;
  }
  .takeaway-box p {
    margin: 0;
    line-height: 1.62;
  }
  .takeaway-box ul {
    margin: 0;
    padding-left: 1.1rem;
  }
  .takeaway-box li {
    margin-bottom: 0.45rem;
  }
  .takeaway-box li:last-child {
    margin-bottom: 0;
  }
  .metric-strip {
    display: grid;
    grid-template-columns: repeat(3, minmax(0, 1fr));
    gap: 0.7rem;
    margin: 1.1rem 0 1.5rem;
  }
  @media (max-width: 620px) {
    .metric-strip {
      grid-template-columns: 1fr;
    }
  }
  .metric-box {
    border: 1px solid var(--global-divider-color, #e4e2df);
    border-top: 2px solid var(--global-divider-color, #c8c5c0);
    border-radius: 6px;
    padding: 0.75rem 0.9rem;
    background: var(--global-card-bg-color, #ffffff);
  }
  .metric-box.accent {
    border-top: 2.5px solid #B8005F;
    background: rgba(184, 0, 95, 0.025);
  }
  .metric-label {
    font-size: 0.78rem;
    font-weight: 600;
    color: var(--global-text-color-light, #666);
    letter-spacing: 0.01em;
    margin-bottom: 0.35rem;
  }
  .metric-box.accent .metric-label {
    color: #B8005F;
  }
  .metric-val {
    font-size: 1.08rem;
    font-weight: 600;
    color: var(--global-text-color, #1b191b);
    font-variant-numeric: tabular-nums;
    line-height: 1.3;
  }
  .metric-sub {
    font-size: 0.8rem;
    color: var(--global-text-color-light, #666);
    margin-top: 0.25rem;
    line-height: 1.35;
  }
  .curve-explorer {
    margin: 1.35rem auto 1.75rem;
    max-width: 760px;
  }
  .cc-frame {
    border: 1px solid var(--global-divider-color, #e6e4e0);
    border-radius: 8px;
    background: #ffffff;
    padding: 0.45rem;
  }
  .cc-single-img {
    width: 100%;
    height: auto;
    display: block;
    border-radius: 4px;
  }
  .curve-controls {
    display: flex;
    flex-direction: column;
    gap: 0.45rem;
    margin-top: 0.75rem;
  }
  .ctrl-row {
    display: flex;
    align-items: center;
    gap: 0.65rem;
    flex-wrap: wrap;
  }
  .ctrl-label {
    font-size: 0.78rem;
    font-weight: 600;
    color: var(--global-text-color-light, #666);
    min-width: 62px;
    letter-spacing: 0.01em;
  }
  .seg-group {
    display: inline-flex;
    flex-wrap: wrap;
    align-items: center;
    gap: 2px;
    padding: 3px;
    background: rgba(127, 127, 127, 0.085);
    border: 1px solid rgba(127, 127, 127, 0.14);
    border-radius: 7px;
  }
  .seg-btn {
    border: none;
    background: transparent;
    color: var(--global-text-color, #2c2a2e);
    font-family: inherit;
    font-size: 0.81rem;
    font-weight: 500;
    line-height: 1.35;
    padding: 0.24rem 0.68rem;
    border-radius: 5px;
    cursor: pointer;
    white-space: nowrap;
    transition: background-color 0.14s ease, color 0.14s ease, box-shadow 0.14s ease;
  }
  .seg-btn:hover:not(.active) {
    background: rgba(127, 127, 127, 0.12);
  }
  .seg-btn.active {
    background: var(--global-bg-color, #ffffff);
    color: #B8005F;
    font-weight: 600;
    box-shadow: 0 1px 2px rgba(0, 0, 0, 0.1);
  }
  .seg-group.seg-setting .seg-btn.active {
    background: var(--global-text-color, #1b191b);
    color: var(--global-bg-color, #ffffff);
    box-shadow: 0 1px 2px rgba(0, 0, 0, 0.14);
  }
  .cc-caption {
    margin-top: 0.65rem;
    text-align: center;
    font-size: 0.86rem;
    color: var(--global-text-color-light, #666);
  }
  .setting-insight {
    margin-top: 0.55rem;
    font-size: 0.94rem;
    color: var(--global-text-color, #222);
  }
  .exp-footnote {
    font-size: 0.88rem;
    color: var(--global-text-color-light, #666);
    margin-top: 0.6rem;
  }
  .wip-callout {
    padding: 0.9rem 1.15rem;
    border-left: 3.5px solid #B8005F;
    background: rgba(184, 0, 95, 0.05);
    border-radius: 0 8px 8px 0;
    margin: 1rem 0 2rem;
  }
  #markdown-content blockquote {
    padding: 0.85rem 1.15rem !important;
    border-left: 3.5px solid #B8005F !important;
    background: rgba(184, 0, 95, 0.05) !important;
    border-radius: 0 8px 8px 0;
    margin: 1.25rem 0 !important;
    font-size: 1rem !important;
    line-height: inherit !important;
  }
  #markdown-content ol.recipe-list li {
    margin-bottom: 0.85rem !important;
  }
  #markdown-content ol.recipe-list li:last-child {
    margin-bottom: 0 !important;
  }
  .wip-callout p:last-child,
  #markdown-content blockquote p:last-child {
    margin-bottom: 0;
  }
  .ref-list {
    padding-left: 1.35rem;
    margin: 0.75rem 0 1.75rem;
    font-size: 0.94rem;
    line-height: 1.6;
  }
  .ref-list li {
    margin-bottom: 0.55rem;
  }
  .ref-list li:last-child {
    margin-bottom: 0;
  }
  @media (max-width: 620px) {
    .exp-table-card {
      width: 100%;
      -webkit-overflow-scrolling: touch;
    }
    .exp-table {
      font-size: 0.74rem;
    }
    .exp-table th,
    .exp-table td,
    .exp-table thead th {
      font-size: 0.74rem;
      padding: 0.36rem 0.3rem;
    }
    .exp-table th:first-child,
    .exp-table td:first-child {
      position: sticky;
      left: 0;
      z-index: 1;
      background: var(--global-bg-color, #fdfbf7);
    }
    .exp-table tr.row-summary td:first-child {
      background: #f5f3ef;
    }
    .exp-table-caption,
    .cc-caption {
      font-size: 0.8rem;
    }
    .takeaway-box {
      padding: 0.75rem 0.85rem;
    }
    .cc-frame {
      overflow-x: hidden;
      padding: 0.25rem 0.15rem;
    }
    .cc-single-img {
      min-width: 0;
      width: 100%;
    }
    .fig-pair-legend {
      gap: 0.35rem 0.85rem;
      padding: 0.45rem 0.5rem;
      font-size: 0.78rem;
    }
    .fig-pair-legend .leg-sep {
      display: none;
    }
    .ctrl-row {
      gap: 0.35rem;
    }
    .ctrl-label {
      min-width: 0;
      width: 100%;
    }
    .seg-btn {
      padding: 0.3rem 0.6rem;
      font-size: 0.78rem;
    }
    .setting-insight {
      font-size: 0.9rem;
    }
    #markdown-content mjx-container[display="true"] {
      max-width: 100%;
      overflow-x: auto;
      overflow-y: hidden;
      padding-bottom: 0.15rem;
      -webkit-overflow-scrolling: touch;
    }
    #markdown-content mjx-container[display="true"] mjx-math {
      font-size: 84% !important;
    }
  }
</style>

<div class="lang-pill-group" role="group" aria-label="Language switcher">
  <button type="button" class="lang-btn active" data-set-lang="en" aria-pressed="true">English</button>
  <button type="button" class="lang-btn" data-set-lang="zh" aria-pressed="false">中文</button>
</div>

<div class="lang-en" markdown="1">
In LLM post-training, Asynchronous Reinforcement Learning (AsyncRL) is both an optimization algorithm problem and a complex systems design problem. Take the recently popular [Score Centering](https://arxiv.org/abs/2609.20807) as an example: given a sampler policy $$\mu$$ and a trainer policy $$\pi$$, from an algorithmic perspective we care about eliminating the gradient drift caused by distribution mismatch between the two, thereby reducing the risk of training collapse.

**In a real system, however, does the trajectory distribution actually consumed by the trainer depend only on the sampler policy $$\mu$$?**

In this post, we argue that in many practical LLM post-training settings, **buffer scheduling** in AsyncRL is often an even more important knob: it largely determines what trajectory distribution the trainer actually sees, how off-policy that data is, and how much bias creeps into the optimization objective. And the key to all of this is **fairness**.
</div>

<div class="lang-zh" markdown="1">
在 LLM Post-training 中，Async Reinforcement Learning (AsyncRL) 既是一个优化算法问题，也是一个复杂的系统设计问题。以最近热度很高的 [Score Centering](https://arxiv.org/abs/2609.20807) 为例，给定 sampler policy $$\mu$$ 和 trainer policy $$\pi$$，我们在算法上关心的是如何消除两者之间的 distribution mismatch 所导致的 gradient drift，降低训练崩塌的风险。

**但在实际的系统中，trainer 实际消费的 trajectory 分布只取决于 sampler policy $$\mu$$ 吗？**

在本文中，我们想指出，在很多实际的 LLM 后训练场景中，AsyncRL 的 buffer scheduling 往往是一个更重要的 knob，在很大程度上决定了 trainer 最终看到什么样的 trajectory 分布，有多 off-policy，以及优化目标有多少 bias。而这一切的关键，就是公平。
</div>

## System Setup

<div class="lang-en" markdown="1">
Production AsyncRL systems are often intricate. To see clearly how the buffer shapes the training data distribution, let us simplify the system into three components: **samplers** generate trajectories, a **rollout buffer** temporarily holds finished trajectories, and the **trainer** updates model weights using batches chosen from the buffer by a **scheduler**.

In practice, we want the trainer to wait for data as little as possible so that it can perform more updates per unit of wall-clock time. To achieve this, we typically configure the system to be slightly *trainer-bound*—meaning the samplers produce trajectories slightly faster than the trainer consumes them. As a result, finished trajectories usually wait in the buffer for a while before being selected for training.
</div>

<div class="lang-zh" markdown="1">
实际的 AsyncRL 系统往往很复杂。为了看清 buffer 如何影响训练数据的分布，我们先把系统简化成三个部分。Samplers 负责生成 trajectories，rollout buffer 暂存已完成的 trajectories，trainer 则用 scheduler 从 buffer 中选出的一个 batch 来更新模型权重。

实际训练中，我们通常希望 trainer 尽量少等数据，让它在单位时间内多训几步。为此，我们会把系统配置成略微 trainer-bound 的状态，也就是说，samplers 生成数据的速度略快于 trainer 消费数据的速度。这样一来，已经完成的 trajectories 往往要在 buffer 里等一会儿，才会被选中用于训练。
</div>

<figure class="fairness-figure">
  <img src="/assets/img/blog/fairness-async-rl/fig1-system-setup.svg" alt="Async RL rollout scheduling architecture: Samplers push finished rollouts to the Rollout buffer, stale rollouts are dropped, Scheduling selects batches for the Trainer, and updated weights flow back to Samplers.">
  <figcaption>
    <span class="lang-en"><strong>Figure 1.</strong> Simplified AsyncRL system: samplers push finished trajectories into a rollout buffer, stale trajectories are evicted, and the scheduler selects batches for the trainer.</span>
    <span class="lang-zh"><strong>图 1.</strong> 简化的 AsyncRL 系统：Samplers 将完成的 rollouts 放入 rollout buffer，过旧样本被淘汰，Scheduler 从中挑选 batch 送给 Trainer。</span>
  </figcaption>
</figure>

<div class="lang-en" markdown="1">
Sampling and training run as two asynchronous loops. By the time a trajectory finishes generating, the trainer may already have stepped several times. We define a trajectory's **staleness** as the number of policy update steps between the policy version that sampled it and the current trainer policy version. Once it enters the buffer, each additional trainer step increments its staleness by 1. Moreover, to prevent training data from becoming overly off-policy, the buffer typically includes an eviction mechanism that drops trajectories whose staleness exceeds a threshold $$k$$.
</div>

<div class="lang-zh" markdown="1">
采样和训练是两个异步运行的 loop。一条 trajectory 刚生成完，trainer 可能就已经更新了好几步。我们把这条 trajectory 采样时的 policy 版本和当前 trainer policy 版本之间相差的更新步数称为它的 **staleness**。在它进入 buffer 之后，trainer 每更新一步，它的 staleness 就会再增加 1。此外，为了避免训练数据过于 off-policy，buffer 通常还会有一个 eviction 机制，淘汰 staleness 超过阈值 $$k$$ 的 trajectories。
</div>

## Optimization Objective

<div class="lang-en" markdown="1">
Now consider a **mix-run** setting where we want to combine prompts from multiple workloads—such as math and coding—in a specified ratio within a single training run. Denoting the target mixed prompt distribution by $$\mathcal{D}$$, our optimization objective is:
</div>

<div class="lang-zh" markdown="1">
接下来，我们考虑一个 mix-run 的 setting。假设我们希望在同一次训练中，按给定的比例混合 math 和 coding 等不同 workload 的 prompts。把混合后的 prompt 分布记为 $$\mathcal{D}$$，我们的优化目标可以写成：
</div>

$$
\max_{\theta}\; J(\theta)
= \mathbb{E}_{x \sim \mathcal{D}}
\Big[\, \mathbb{E}_{\tau \sim \pi_{\theta}(\cdot \mid x)}
\big[\, R(x,\tau) \,\big] \,\Big]
$$

<div class="lang-en" markdown="1">
There are two layers of sampling here: we first draw a prompt $$x$$ from $$\mathcal{D}$$, and then sample a trajectory $$\tau$$ from the current trainer policy $$\pi_\theta$$. Together, these two steps define the target joint distribution we want the trainer to see:
</div>

<div class="lang-zh" markdown="1">
这里有两层采样。我们先从 $$\mathcal{D}$$ 中抽取一个 prompt $$x$$，再用当前的 trainer policy $$\pi_\theta$$ 生成一条 trajectory $$\tau$$。这两步决定了我们希望 trainer 看到的 joint distribution：
</div>

$$
P_\theta(x,\tau) = \mathcal{D}(x)\,\pi_\theta(\tau \mid x).
$$

<div class="lang-en" markdown="1">
**What distribution does the batch actually drawn from the buffer at each step follow? That is determined precisely by the scheduling policy.**
</div>

<div class="lang-zh" markdown="1">
**那么，trainer 每一步从 buffer 里拿到的 batch 又服从什么分布呢？恰恰是 Scheduler 策略决定了这一点。**
</div>

## First In, First Out (FIFO)

<div class="lang-en" markdown="1">
Let us start with the most common strategy: **FIFO**. Here, queue order is defined by the policy version used at sampling time—at each step, the scheduler prioritizes trajectories in the buffer with the largest staleness, regardless of when they arrived in the queue.

Returning to our optimization objective: if each prompt produces one trajectory and every trajectory is eventually consumed once, FIFO introduces no extra bias to the outer prompt distribution $$\mathcal{D}$$. The inner distribution is a mixture of sampler policies $$\mu_v$$ across different versions:
</div>

<div class="lang-zh" markdown="1">
我们先以最常用的 FIFO 策略举例。这里的 buffer 选取的先后顺序按采样时的 policy version 算。每一步，scheduler 优先选取 buffer 中 staleness 最大的 trajectories，跟它们什么时候入队无关。

回到上面的优化目标。如果每个 prompt 生成一条 trajectory，且最终都被用到一次，FIFO 就不会对外层的 prompt 分布 $$\mathcal{D}$$ 引入额外偏差。内层则是不同版本的 sampler policy $$\mu_v$$ 的混合：
</div>

$$
Q^{\mathrm{FIFO}}(x,\tau)
= \underbrace{\mathcal{D}^{\mathrm{FIFO}}(x)\vphantom{\sum_v}}_{=\,\mathcal{D}(x)}
\;\cdot\;
\underbrace{\sum_v w_v^{\mathrm{FIFO}}(x)\,\mu_v(\tau \mid x)}_{\text{mixture of sampler policies}}
$$

<div class="lang-en" markdown="1">
Here, the weights $$w_v^{\mathrm{FIFO}}(x)$$ represent the fraction of each sampler policy version $$v$$ among the FIFO-selected samples for prompt $$x$$.

Under these assumptions, FIFO preserves the target proportions across workloads, but at a cost: trajectories that are initially very fresh may still have to sit in the buffer for many steps. For example, when co-training single-turn Math and multi-turn SWE, Math trajectories typically finish much faster and enter the buffer with much smaller staleness. Yet under FIFO, they must wait until SWE trajectories generated by earlier policy versions are drained first—unnecessarily inflating their staleness.
</div>

<div class="lang-zh" markdown="1">
这里的权重 $$w_v^{\mathrm{FIFO}}(x)$$ 表示在 FIFO 选中的样本中，给定 prompt $$x$$ 时，各个 sampler policy 版本所占的比例。

在上面的假设下，FIFO 保留了各个 workload 的采样比例，代价是原本很新的 trajectory 也可能在 buffer 里等上好几步。举例来说，混训 single-turn 的 Math 和 multi-turn 的 SWE 时，Math trajectories 通常完成得更快，入队时的 staleness 也更小。但在 FIFO 下，它们还得等 buffer 里那些由更早版本的 policy 生成的 SWE trajectories 先被选走，白白增加了 staleness。
</div>

<figure class="fairness-figure">
  <img src="/assets/img/blog/fairness-async-rl/fig2-fifo-waiting.svg?v=4" alt="SWE starts with an older policy. Math starts later but finishes its rollout first. Both wait in the buffer. FIFO trains SWE first, then Math.">
  <figcaption>
    <span class="lang-en"><strong>Figure 2.</strong> Under FIFO (ordered by policy version), SWE starts with an older policy while Math starts later and finishes its rollout first; yet Math sits waiting in the buffer while FIFO trains SWE first, then Math—accumulating extra staleness.</span>
    <span class="lang-zh"><strong>图 2.</strong> 在按 policy 版本排序的 FIFO 下，SWE 以较早版本的 policy 启动，Math 启动更晚却更早完成 rollout；但 FIFO 会先训练 SWE 再训练 Math，导致 Math 在 buffer 中白白等待并积累额外 staleness。</span>
  </figcaption>
</figure>

## Last In, First Out (LIFO)

<div class="lang-en" markdown="1">
Consider Math alone for a moment: if there is already a much fresher Math trajectory sitting in the buffer, why insist on picking an older, staler Math trajectory first? Reversing FIFO gives us **LIFO**: at every step, the scheduler prioritizes trajectories in the buffer with the newest policy version—i.e., the smallest staleness.

Suppose for now that given a prompt and policy version, every trajectory is equally likely to be selected. Writing the LIFO training distribution in the same form as FIFO yields:
</div>

<div class="lang-zh" markdown="1">
先只看 Math。既然 buffer 里明明有更 fresh 的 Math trajectory，为什么非要先选另一条 staleness 更大的 Math trajectory 呢？把 FIFO 的顺序反过来，就得到了 LIFO。每一步，scheduler 都优先选取 buffer 里 policy version 最新、也就是 staleness 最小的 trajectories。

先假设在给定 prompt 和 policy version 的情况下，每条 trajectory 被选中的概率相同。沿用 FIFO 的写法，LIFO 下的训练数据分布可以写成：
</div>

$$
Q^{\mathrm{LIFO}}(x,\tau)
= \underbrace{\mathcal{D}^{\mathrm{LIFO}}(x)\vphantom{\sum_v}}_{\text{workload bias}}
\;\cdot\;
\sum_v w_v^{\mathrm{LIFO}}(x)\,\mu_v(\tau \mid x)
$$

<div class="lang-en" markdown="1">
Looking at the inner expectation, LIFO shifts weight toward newer sampler policies, reducing the average staleness of selected trajectories. But does the outer prompt distribution stay the same? If, whenever a batch is formed, the buffer contains enough Math trajectories fresher than SWE trajectories, SWE will be skipped over and over again until its staleness exceeds the eviction threshold and it gets dropped. Thus, even if we mix Math and SWE at a 1:1 target ratio, the fraction of Math actually seen by the trainer can end up far higher than half.

In other words, **LIFO reduces staleness, but at the risk of introducing bias into the outer workload distribution.**
</div>

<div class="lang-zh" markdown="1">
先看内层的期望，LIFO 让更新的 sampler policy 在混合分布中占了更大的权重，选出的 trajectories 的平均 staleness 也就更小了。但外层的 prompt 分布还和原来一样吗？如果每次选 batch 时，buffer 里都有足够多比 SWE 更 fresh 的 Math trajectories，SWE 就会一次次被跳过，直到 staleness 超过上限而被 evict。这样一来，即使我们按 1:1 的比例混合 Math 和 SWE，trainer 最终看到的 Math 占比也可能远高于一半。

换句话说，LIFO 降低了 staleness，却可能给外层的 workload 分布引入 bias。
</div>

<figure class="fairness-figure">
  <img src="/assets/img/blog/fairness-async-rl/fig3-lifo-workload-bias.svg" alt="Illustrative workload mix showing a 50/50 Target mix of Math and SWE turning into an 18 Math / 2 SWE Trainer mix under LIFO scheduling.">
  <figcaption>
    <span class="lang-en"><strong>Figure 3.</strong> Under global LIFO, fast-returning Math trajectories consistently jump ahead of slower SWE trajectories, skewing a 1:1 target mix heavily toward Math in the trainer batches.</span>
    <span class="lang-zh"><strong>图 3.</strong> 在全局 LIFO 调度下，返回更快的 Math 不断排在 SWE 前面，使原本 1:1 的目标混合比例在 trainer 侧严重偏向 Math。</span>
  </figcaption>
</figure>

<div class="lang-en" markdown="1">
> By the same reasoning, if the scheduler uses uniform **Random Sampling**, its behavior sits squarely between FIFO and LIFO—yielding both intermediate staleness and intermediate workload distribution bias.
</div>

<div class="lang-zh" markdown="1">
> 举一反三，我们也可以轻松发现，如果 Scheduler 在这里采取均匀的 Random Sampling，在这里就是居于 FIFO 和 LIFO 之间的一个效果，介于两者之间的 staleness，同时也是介于两者之间的 workload 分布 bias。
</div>

## Fairness between Workloads

<div class="lang-en" markdown="1">
Let us go back to our original objective. We want to preserve the outer workload mixture while keeping the inner sampler policy as close as possible to the current trainer policy. A very simple solution is to **allocate batch slots across workloads according to the target mixture ratios, and apply LIFO within each workload.**
</div>

<div class="lang-zh" markdown="1">
回到最初的优化目标。我们希望保留外层的 workload 混合比例，同时让内层的 sampler policy 尽可能接近当前的 trainer policy。一个非常简单的做法是，**在不同 workload 之间按目标比例分配 batch slots，在每个 workload 内部用 LIFO。**
</div>

<figure class="fairness-figure">
  <img src="/assets/img/blog/fairness-async-rl/fig4-workload-fairness.svg" alt="Comparison of FIFO, LIFO, and LIFO with Fairness across 12 buffer slots ordered by increasing staleness.">
  <figcaption>
    <span class="lang-en"><strong>Figure 4.</strong> Comparison of FIFO, LIFO, and LIFO with Fairness on the same buffer ordered by increasing staleness. Enforcing per-workload quotas preserves the 1:1 Math/SWE ratio while picking the freshest trajectories within each workload.</span>
    <span class="lang-zh"><strong>图 4.</strong> 在同一条按 staleness 递增排列的 buffer 上对比 FIFO、LIFO 与 LIFO with Fairness：按 workload 分配配额后，既保住了 1:1 的 Math/SWE 比例，又在各自内部选到了最新样本。</span>
  </figcaption>
</figure>

<div class="lang-en" markdown="1">
As long as each workload has enough available trajectories in the buffer, this strategy minimizes the average staleness of the current batch subject to the workload quotas:
</div>

<div class="lang-zh" markdown="1">
只要每个 workload 都有足够的 trajectories 可选，这个策略就能在满足配额的前提下，最小化当前 batch 的平均 staleness：
</div>

$$
\min_{B \subseteq \mathcal{B}}\;\frac{1}{|B|}\sum_{i \in B} a_i
\quad\text{s.t.}\quad |B \cap W_j| = b_j,\quad \forall j.
$$

<div class="lang-en" markdown="1">
Here, $$\mathcal{B}$$ is the set of all available trajectories in the buffer, $$B$$ is the selected batch, $$a_i$$ is the staleness of trajectory $$i$$, $$W_j$$ is the set of trajectories belonging to workload $$j$$, and $$b_j$$ is the number of batch slots allocated to workload $$j$$.
</div>

<div class="lang-zh" markdown="1">
这里，$$\mathcal{B}$$ 是 buffer 中所有可选的 trajectories，$$B$$ 是当前选出的 batch。$$a_i$$ 是第 $$i$$ 条 trajectory 的 staleness，$$W_j$$ 是属于 workload $$j$$ 的 trajectories 集合，$$b_j$$ 是分给它的 batch slots 数量。
</div>

## Fairness within Workloads

<div class="lang-en" markdown="1">
**Is fairness *between* workloads enough on its own?**

Look back at the LIFO equation above. When we wrote the inner distribution as a weighted average of sampler policies $$\mu_v$$, we made a hidden assumption: that for a fixed prompt and a fixed policy version, the trajectories actually consumed by the trainer still follow the original sampler policy $$\mu_v$$.

Unfortunately, in realistic, complex workloads, this assumption breaks down. Suppose we use the same policy version $$v$$ to sample multiple trajectories for the same prompt $$x$$ simultaneously. Let $$T$$ be the time required for a trajectory to go from the start of sampling through verification and into the buffer. If we only look at trajectories that have already returned by time $$t$$, we are implicitly conditioning on the event $$T \le t$$. Whenever different trajectories have different probabilities of returning by time $$t$$, the two distributions no longer match:
</div>

<div class="lang-zh" markdown="1">
**我们只靠不同 workloads 之间的 fairness，就够了吗？**

回头看一下前面 LIFO 的公式。把不同版本的 sampler policy 做加权平均时，我们其实做了一个假设。给定同一个 prompt 和同一个 policy version，trainer 实际消费的 trajectories 仍然服从原来的 sampler policy $$\mu_v$$。

很不幸的是，在各种复杂的 workload 下，这并不成立。假设我们用同一个版本 $$v$$ 的 sampler policy，对同一个 prompt $$x$$ 同时采样多条 trajectories。记一条 trajectory 从开始采样到完成验证、进入 buffer 所需的时间为 $$T$$。如果我们只看截至时刻 $$t$$ 已经返回的 trajectories，就多了一个条件 $$T \le t$$。只要不同 trajectories 在这段时间内返回的概率不同，两个分布就不再相同，即：
</div>

$$
\mu_v(\cdot \mid x) \neq \mu_v(\cdot \mid x, T \le t)
$$

<div class="lang-en" markdown="1">
For example, on the exact same Math problem, short trajectories may have already returned while long trajectories are still being generated. **As a result, LIFO systematically favors short trajectories while making long ones much harder to select.** In AsyncRL, this has a very concrete consequence: it becomes difficult to effectively penalize runaway overthinking.
</div>

<div class="lang-zh" markdown="1">
比如，同一道 Math 题，在 staleness 还很小的时候，短的 trajectories 可能已经回来了，长的还在生成。**这样一来，LIFO 就容易偏向短的 trajectories，长的则更难被选中。** 这在 AsyncRL 里有个很实际的后果。我们很难有效地 penalize 所谓的“雷霆大思考”。
</div>

<figure class="fairness-figure">
  <img src="/assets/img/blog/fairness-async-rl/fig5-within-workload-bias.svg?v=4" alt="Timeline showing short vs long trajectories from the same prompt and policy: the short rollout finishes and sits in the buffer before batch selection, while the long rollout is still generating.">
  <figcaption>
    <span class="lang-en"><strong>Figure 5.</strong> Even for the same prompt and policy version, short trajectories enter the buffer before batch selection while long trajectories are still generating—creating an inherent length bias under LIFO.</span>
    <span class="lang-zh"><strong>图 5.</strong> 即使来自同一个 prompt 和同一版 policy，短 trajectory 在 batch 选取前就已入队，长 trajectory 仍在生成中，导致 LIFO 天然偏向短样本。</span>
  </figcaption>
</figure>

<div class="lang-en" markdown="1">
**This means we need *more* fairness.**

Interestingly, while we have been talking about how to reduce staleness, part of a trajectory's staleness is already fixed the moment it enters the buffer ([Li et al., 2026](https://arxiv.org/abs/2609.36830)):
</div>

<div class="lang-zh" markdown="1">
**这也意味着我们需要更多的 fairness。**

有意思的是，前面我们一直在讨论怎么降低 staleness，但其实一条 trajectory 进入 buffer 的时候，它的一部分 staleness 就已经确定了（[Li et al., 2026](https://arxiv.org/abs/2609.36830)）：
</div>

$$
a = \underbrace{a_{\mathrm{generation}}}_{\substack{\text{before entering} \\ \text{the buffer}}}
  \;+\;
  \underbrace{a_{\mathrm{waiting}}\vphantom{a_{\mathrm{generation}}}}_{\substack{\text{waiting} \\ \text{in the buffer}}}
$$

<div class="lang-en" markdown="1">
We call the staleness a trajectory already has upon entering the buffer its **generation staleness**, and the number of trainer steps that elapse between enqueueing and selection its **waiting staleness**. The catch is that thinking longer, making more tool calls, or simply running more test rounds all increase a trajectory's generation staleness. **When we select training data based on generation staleness, we are indirectly selecting on the model's generated content and behavior.**

Returning to our mixture equation, we want to assign larger weight to newer policy versions while preserving, as faithfully as possible, the original trajectory distribution generated by each version:
</div>

<div class="lang-zh" markdown="1">
一条 trajectory 入队时已经有的 staleness，我们称为 generation staleness。从入队到被选中，trainer 又更新了多少步，就是它的 waiting staleness。问题在于，模型多想一会儿、多调几次工具，甚至只是多跑几轮测试，都可能让一条 trajectory 入队时的 staleness 更大。**当我们根据 generation staleness 挑选训练数据时，也在间接地挑选模型生成的内容和行为。**

回到前面的 mixture 公式。我们希望给更新的 policy version 更大的权重，同时尽可能保留每个版本原本生成的 trajectory 分布：
</div>

$$
Q^{\mathcal{S}}(\tau \mid x)
= \sum_v
\underbrace{w_v^{\mathcal{S}}(x)\vphantom{\mu_v^{\mathcal{S}}}}_{\substack{\text{favor newer} \\ \text{versions}}}
\;\cdot\;
\underbrace{\mu_v^{\mathcal{S}}(\tau \mid x)}_{\approx\,\mu_v(\tau \mid x)}
$$

<div class="lang-en" markdown="1">
Here, $$\mathcal{S}$$ denotes the scheduling strategy. Given prompt $$x$$, $$Q^{\mathcal{S}}$$ is the trajectory distribution actually seen by the trainer, and $$w_v^{\mathcal{S}}(x)$$ is the share of policy version $$v$$ among trained samples. Fixing policy version $$v$$, $$\mu_v^{\mathcal{S}}$$ is that version's effective trajectory distribution after scheduling.

Can we reuse the exact same idea from above? Within a single workload, since generation staleness itself is not directly observable, we can partition trajectories into buckets by **generation time**, **enforce fairness across buckets, and apply LIFO inside each bucket.** Even for trajectories with long generation times, we can still pick the freshest ones among them without forcing them to compete directly against short trajectories.

Concretely, we partition a workload's trajectories into $$K$$ clusters based on generation time. Ideally, if all trajectories in the same cluster have similar generation time (and thus similar generation staleness), then applying LIFO within a cluster is equivalent to prioritizing trajectories with the smallest waiting staleness.

In practice, however, generation time is noisy—for instance, verifier queuing can land a very short trajectory in the same bucket as a very long chain-of-thought trajectory. Therefore, when clustering, we can also incorporate other intrinsic features of each trajectory, such as generated token count, number of tool calls, or advantage.

Suppose a workload is allocated $$b$$ batch slots. We assign quotas to clusters in proportion to their sample counts in the current buffer (rounding so the total remains $$b$$), select the freshest samples inside each cluster via LIFO, and take their union as the workload's batch $$B$$:
</div>

<div class="lang-zh" markdown="1">
这里，$$\mathcal{S}$$ 是 scheduling strategy。给定 prompt $$x$$，$$Q^{\mathcal{S}}$$ 是 trainer 实际看到的 trajectory 分布，$$w_v^{\mathcal{S}}$$ 是各个 policy version 在训练样本中的占比。再固定 policy version $$v$$，带上标 $$\mathcal{S}$$ 的 $$\mu_v^{\mathcal{S}}$$ 就是这一版本经过调度后的 trajectory 分布。

那我们能不能沿用上面的做法？在同一个 workload 内，由于 generation staleness 本身不可得知，我们可以按 **generation time** 把 trajectories 分成几个 buckets，**在不同 bucket 之间保证 fairness，在每个 bucket 内部使用 LIFO。** 对于那些生成时间很长的 trajectories，我们同样可以从中挑出最新的，而不用让它们和短的 trajectories 直接竞争。

具体来说，我们把同一个 workload 的 trajectories 按 generation time 分成 $$K$$ 类。理想情况下，如果同一类里的 trajectories 具有相近的 generation time（从而对应相近的 generation staleness），那么类内用 LIFO 就等价于优先选取 waiting staleness 最小的 trajectories。

不过，generation time 里也有 noise。比如 verifier 排队久一点，一条很短的 trajectory 也可能和一条 cot 很长的 trajectory 被分到同一类。所以在聚类时，我们还可以把生成的 token 数、tool call 次数，advantage 等反映 trajectory 本身其它的特征也考虑进来。

假设这个 workload 分到了 $$b$$ 个 batch slots。我们按各个 cluster 在当前 buffer 中的样本占比分配配额，取整后总数仍为 $$b$$。每个 cluster 内用 LIFO 选出最新的样本，合起来就是这个 workload 的 batch $$B$$：
</div>

$$
\underbrace{b_c}_{\substack{\text{quota for} \\ \text{cluster } c}}
\approx b\,\frac{|C_c|}{\sum_{i=1}^{K} |C_i|},
\qquad
B = \bigcup_{c=1}^{K} \operatorname{LIFO}\bigl(\,\underbrace{C_c}_{\text{cluster } c},\, b_c\,\bigr).
$$

<figure class="fairness-figure">
  <img src="/assets/img/blog/fairness-async-rl/fig6-cluster-lifo.svg?v=2" alt="Two scatter plots of Token count vs Generation time showing a single workload partitioned into 3 clusters, with LIFO selecting the newest policy versions inside each cluster.">
  <figcaption>
    <span class="lang-en"><strong>Figure 6.</strong> Within a single workload, trajectories are clustered by generation time and intrinsic features (such as token count), and LIFO selects the newest policy versions proportionally inside each cluster.</span>
    <span class="lang-zh"><strong>图 6.</strong> 在单个 workload 内，按 generation time 与内生特征（如 token 数）聚类，再在每个类内部按比例用 LIFO 选出最新版本的样本。</span>
  </figcaption>
</figure>

## Algorithm

<div class="lang-en" markdown="1">
At each step, our scheduler builds a training batch in four steps:

1. **Staleness eviction.** Drop trajectories whose staleness exceeds the threshold $$k$$.
2. **Between-workload quotas.** Allocate each workload $$j$$ its target share $$p_j$$, with bounded slack $$[(1-\varepsilon)p_j,\,(1+\varepsilon)p_j]$$ before waiting for slower workloads.
3. **Within-workload clustering.** Run $$K$$-means on standardized **signed advantage** and **log generation time**, and split each workload's quota by cluster arrival share.
4. **Within-cluster Soft LIFO.** Rank cluster $$c$$'s waiting trajectories by freshness $$(r = 0, 1, \dots)$$ and draw without replacement with weight $$w(r) = 2^{-r / h_c}$$, $$h_c = \max(b_c, 1).$$
{: .recipe-list}
</div>

<div class="lang-zh" markdown="1">
每一步训练时，scheduler 按以下四步从 buffer 中选出一个 batch：

1. **Staleness eviction.** 丢弃 staleness 超过上限 $$k$$ 的 trajectories。
2. **Between-workload quotas.** 按目标比例 $$p_j$$ 分配每个 workload 的配额，允许在 $$[(1-\varepsilon)p_j,\,(1+\varepsilon)p_j]$$ 内小幅浮动，超出则等待慢的 workload。
3. **Within-workload clustering.** 用标准化的 **signed advantage** 和 **log generation time** 做 $$K$$-means 聚类，按各个 cluster 的近期到达比例分配配额。
4. **Within-cluster Soft LIFO.** 在 cluster $$c$$（配额 $$b_c$$）内按 freshness 排序（$$r = 0, 1, \dots$$），以权重 $$w(r) = 2^{-r / h_c}$$（$$h_c = \max(b_c, 1)$$）无放回采样。
{: .recipe-list}
</div>

## Experiments

<div class="lang-en" markdown="1">
We train with GRPO with [Score Centering](https://arxiv.org/abs/2609.20807) and a staleness-scaled [KL penalty](https://normaluhr.github.io/en/p/score-function-centering-kl/) toward the sampler policy. For a token $$y$$ with staleness $$a$$, the per-token loss is:
</div>

<div class="lang-zh" markdown="1">
我们训练用 GRPO with [Score Centering](https://arxiv.org/abs/2609.20807) + 按 staleness 缩放的 [KL penalty](https://normaluhr.github.io/en/p/score-function-centering-kl/)。对 staleness 为 $$a$$ 的 token $$y$$，单 token loss 为：
</div>

$$
\begin{gathered}
\mathcal{L}(y)
= -A\bigl(\log \pi_\theta(y) - \mathbb{E}_{\mu}[\log \pi_\theta]\bigr)
+ \beta_a\,\mathrm{KL}(\mu \,\Vert\, \pi_\theta), \\[4pt]
\beta_a = \begin{cases} 0.3 / \sqrt{a}, & a \ge 1, \\ 0, & a = 0. \end{cases}
\end{gathered}
$$

<div class="lang-en" markdown="1">
Here $$\mathbb{E}_\mu[\log \pi_\theta]$$ is estimated from the sampler's top-128 logprobs, and advantages are group-centered without std normalization, $$A = 2\,(r - \bar{r}_{\text{group}})$$, with group size 8. Each step uses a batch size of 128 trajectories (16 prompt groups × 8), optimized with SGD (`lr = 0.02`, grad-norm clip `1.0`, temperature `1.0`).

Each run uses 4 GPUs (1 [TorchTitan trainer](https://yichuan-w.github.io/blog/GDN-train-inference-mismatch-asyncRL/), 3 vLLM samplers), with generation throughput kept around 1.4× training consumption and eviction cap $$k = 256$$ ($$k = 512$$ for the 2,000-step Setting 4). To simulate tool and verifier latency, we add a fixed per-round delay (Search-QA 200 s, FrozenLake 100 s, GSM8K 90 s, Sokoban 30 s, Countdown & WebShop 0 s). We compare **FIFO**, **Windowed FIFO** (the scheduler used for [MiniMax-M2](https://arxiv.org/abs/2605.26494), Sec. 6.2.4: among the rollouts inside a sliding window at the head of the dispatch order, the earliest finished is trained first), **Random**, **Workload-fair FIFO / Random / LIFO**, and **Ours** ($$K = 8$$). All numbers are single runs; repeating a run shifts the final score by roughly 0.03–0.08.

For the multi-turn SWE settings (Settings 7, 10, and 12), we mix in 20% software-engineering tasks built from [SWE-smith](https://github.com/SWE-bench/SWE-smith) (up to 10 turns in Docker, scored by unit tests). After verifying gold patches across 58 Python repos and filtering for Qwen3.5-2B solvability (≥2/16 pass rate), we obtain **390 training tasks** (48 repos) and a disjoint held-out eval set (`avg@16`): **45 tasks** in Setting 7 (32 seen, 13 unseen repos), expanded to **102 tasks** across 39 repos in Settings 10 and 12 (61 seen, 41 unseen).
</div>

<div class="lang-zh" markdown="1">
这里 $$\mathbb{E}_\mu[\log \pi_\theta]$$ 用 sampler 的 top-128 logprobs 估计，advantage 做 group-centering 但不做 std normalization，$$A = 2\,(r - \bar{r}_{\text{group}})$$，group size 为 8。每步 batch size 为 128 条 trajectories（16 groups × 8），用 SGD 优化（`lr = 0.02`，grad-norm clip `1.0`，temperature `1.0`）。

系统方面，每次 run 使用 4 张 GPU（1 张 [TorchTitan trainer](https://yichuan-w.github.io/blog/GDN-train-inference-mismatch-asyncRL/)，3 张 vLLM samplers），generation 速度控制在训练消费的约 1.4×，eviction 上限 $$k = 256$$（2,000 步的 Setting 4 为 $$k = 512$$）。为了模拟真实的 tool 和 verifier 耗时，我们给不同 workload 加了固定的单轮 delay（Search-QA 200 s、FrozenLake 100 s、GSM8K 90 s、Sokoban 30 s、Countdown 与 WebShop 0 s）。我们对比 **FIFO**、**Windowed FIFO**（[MiniMax-M2](https://arxiv.org/abs/2605.26494) 6.2.4 节使用的 scheduler：在按发出顺序排的队头滑动窗口内，最先完成的 rollout 先训练）、**Random**、**Workload-fair FIFO / Random / LIFO** 以及 **Ours**（$$K = 8$$）。所有结果均为单次 run，重跑一次最终 score 的波动约在 0.03–0.08。

在 multi-turn SWE 的配置（Setting 7、10、12）中，我们混入了 20% 基于 [SWE-smith](https://github.com/SWE-bench/SWE-smith) 构建的 SWE tasks（Docker 容器内最多 10 turns，按 unit test 给 0/1 reward）。我们在 58 个 Python repos 上验证 gold patch，并筛选 Qwen3.5-2B 可解的题目（pass rate ≥ 2/16），得到 **390 个 train tasks**（48 个 repos）和完全不相交的 held-out eval set（`avg@16`）：Setting 7 使用 **45 个 tasks**（32 seen、13 unseen repos），Setting 10 和 12 扩展到 **102 个 tasks**（39 个 repos，61 seen、41 unseen）。
</div>

<div class="exp-table-card">
  <table class="exp-table">
    <thead>
      <tr>
        <th class="nowrap">Setting</th>
        <th class="nowrap">Model</th>
        <th>Workload Mix</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td class="nowrap"><strong>1</strong></td>
        <td class="nowrap">Qwen3-0.6B</td>
        <td>Search-QA 15% · FrozenLake 40% · Sokoban 15% · Countdown 30%</td>
      </tr>
      <tr>
        <td class="nowrap"><strong>2</strong></td>
        <td class="nowrap">Qwen3-0.6B</td>
        <td>Search-QA 15% · WebShop 40% · Sokoban (harder) 15% · Countdown 30%</td>
      </tr>
      <tr>
        <td class="nowrap"><strong>3</strong></td>
        <td class="nowrap">Qwen3-0.6B</td>
        <td>Search-QA 40% · WebShop 15% · Sokoban 30% · Countdown 15%</td>
      </tr>
      <tr>
        <td class="nowrap"><strong>4</strong></td>
        <td class="nowrap">Qwen3-0.6B</td>
        <td>GSM8K 40% · Search-QA 20% · Sokoban 20% · Countdown 20%</td>
      </tr>
      <tr class="midrule">
        <td class="nowrap"><strong>5</strong></td>
        <td class="nowrap">Qwen3.5-2B</td>
        <td>Same as Setting 1</td>
      </tr>
      <tr>
        <td class="nowrap"><strong>6</strong></td>
        <td class="nowrap">Qwen3.5-2B</td>
        <td>Search-QA 35% · FrozenLake 35% · Sokoban 20% · Countdown 10%</td>
      </tr>
      <tr>
        <td class="nowrap"><strong>7</strong></td>
        <td class="nowrap">Qwen3.5-2B</td>
        <td>Setting 1 workloads 80% · multi-turn SWE-smith 20%</td>
      </tr>
      <tr class="midrule">
        <td class="nowrap"><strong>8</strong></td>
        <td class="nowrap">Qwen3.5-4B</td>
        <td>Same as Setting 1</td>
      </tr>
      <tr>
        <td class="nowrap"><strong>9</strong></td>
        <td class="nowrap">Qwen3.5-4B</td>
        <td>Same as Setting 6</td>
      </tr>
      <tr>
        <td class="nowrap"><strong>10</strong></td>
        <td class="nowrap">Qwen3.5-4B</td>
        <td>Same as Setting 7</td>
      </tr>
      <tr class="midrule">
        <td class="nowrap"><strong>11</strong></td>
        <td class="nowrap">Qwen3.5-9B</td>
        <td>Same as Setting 1</td>
      </tr>
      <tr>
        <td class="nowrap"><strong>12</strong></td>
        <td class="nowrap">Qwen3.5-9B</td>
        <td>Same as Setting 7</td>
      </tr>
    </tbody>
  </table>
  <p class="exp-table-caption">
    <span class="lang-en"><strong>Table 1.</strong> All 12 multi-workload experimental settings across Qwen3-0.6B, Qwen3.5-2B, Qwen3.5-4B, and Qwen3.5-9B.</span>
    <span class="lang-zh"><strong>表 1.</strong> 涵盖 Qwen3-0.6B、Qwen3.5-2B、Qwen3.5-4B 与 Qwen3.5-9B 的全部 12 组 multi-workload setting。</span>
  </p>
</div>

### Main Results

<div class="lang-en" markdown="1">
Table 2 shows the mix-weighted held-out scores across all 12 settings at matched training steps (1,000 steps; 2,000 in Setting 4).
</div>

<div class="lang-zh" markdown="1">
表 2 汇报全部 12 组 setting 在相同训练步数下（1,000 步；Setting 4 为 2,000 步）的 mix-weighted held-out validation score：
</div>

<div class="exp-table-card">
  <table class="exp-table">
    <thead>
      <tr>
        <th class="nowrap">Setting</th>
        <th class="num">FIFO</th>
        <th class="num">Windowed<br>FIFO</th>
        <th class="num">Random</th>
        <th class="num">Workload-fair<br>FIFO</th>
        <th class="num">Workload-fair<br>Random</th>
        <th class="num">Workload-fair<br>LIFO</th>
        <th class="num col-ours">Ours</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td class="nowrap">1</td>
        <td class="num">0.198</td>
        <td class="num">0.292</td>
        <td class="num">0.278</td>
        <td class="num">0.305</td>
        <td class="num">0.291</td>
        <td class="num">0.300</td>
        <td class="num col-ours"><strong>0.367</strong></td>
      </tr>
      <tr>
        <td class="nowrap">2</td>
        <td class="num">0.357</td>
        <td class="num">0.407</td>
        <td class="num">0.423</td>
        <td class="num">0.366</td>
        <td class="num"><strong>0.439</strong></td>
        <td class="num">0.432</td>
        <td class="num col-ours">0.400</td>
      </tr>
      <tr>
        <td class="nowrap">3</td>
        <td class="num">0.345</td>
        <td class="num">0.344</td>
        <td class="num">0.298</td>
        <td class="num">0.333</td>
        <td class="num"><strong>0.353</strong></td>
        <td class="num">0.323</td>
        <td class="num col-ours">0.347</td>
      </tr>
      <tr>
        <td class="nowrap">4</td>
        <td class="num">0.553</td>
        <td class="num">0.473</td>
        <td class="num">0.538</td>
        <td class="num">0.491</td>
        <td class="num">0.540</td>
        <td class="num">0.556</td>
        <td class="num col-ours"><strong>0.574</strong></td>
      </tr>
      <tr class="midrule">
        <td class="nowrap">5</td>
        <td class="num">0.567</td>
        <td class="num">0.499</td>
        <td class="num">0.596</td>
        <td class="num">0.517</td>
        <td class="num">0.602</td>
        <td class="num">0.642</td>
        <td class="num col-ours"><strong>0.657</strong></td>
      </tr>
      <tr>
        <td class="nowrap">6</td>
        <td class="num">0.517</td>
        <td class="num">0.471</td>
        <td class="num">0.493</td>
        <td class="num">0.503</td>
        <td class="num"><strong>0.635</strong></td>
        <td class="num">0.572</td>
        <td class="num col-ours">0.593</td>
      </tr>
      <tr>
        <td class="nowrap">7</td>
        <td class="num">0.525</td>
        <td class="num">0.621</td>
        <td class="num">0.632</td>
        <td class="num">0.646</td>
        <td class="num">0.644</td>
        <td class="num">0.672</td>
        <td class="num col-ours"><strong>0.678</strong></td>
      </tr>
      <tr class="midrule">
        <td class="nowrap">8</td>
        <td class="num">0.616</td>
        <td class="num">0.616</td>
        <td class="num">0.673</td>
        <td class="num">0.540</td>
        <td class="num">0.731</td>
        <td class="num">0.684</td>
        <td class="num col-ours"><strong>0.734</strong></td>
      </tr>
      <tr>
        <td class="nowrap">9</td>
        <td class="num">0.567</td>
        <td class="num">0.563</td>
        <td class="num">0.659</td>
        <td class="num">0.539</td>
        <td class="num">0.644</td>
        <td class="num"><strong>0.672</strong></td>
        <td class="num col-ours">0.663</td>
      </tr>
      <tr>
        <td class="nowrap">10</td>
        <td class="num">0.688</td>
        <td class="num">0.687</td>
        <td class="num">0.716</td>
        <td class="num">0.708</td>
        <td class="num"><strong>0.773</strong></td>
        <td class="num">0.761</td>
        <td class="num col-ours">0.772</td>
      </tr>
      <tr class="midrule">
        <td class="nowrap">11</td>
        <td class="num">0.689</td>
        <td class="num">0.709</td>
        <td class="num">0.738</td>
        <td class="num">0.690</td>
        <td class="num"><strong>0.754</strong></td>
        <td class="num">0.739</td>
        <td class="num col-ours">0.747</td>
      </tr>
      <tr>
        <td class="nowrap">12</td>
        <td class="num">0.753</td>
        <td class="num">0.742</td>
        <td class="num">0.770</td>
        <td class="num">0.771</td>
        <td class="num">0.777</td>
        <td class="num"><strong>0.784</strong></td>
        <td class="num col-ours"><strong>0.784</strong></td>
      </tr>
      <tr class="midrule row-summary">
        <td class="nowrap">Mean</td>
        <td class="num">0.531</td>
        <td class="num">0.535</td>
        <td class="num">0.568</td>
        <td class="num">0.534</td>
        <td class="num">0.599</td>
        <td class="num">0.595</td>
        <td class="num col-ours"><strong>0.610</strong></td>
      </tr>
    </tbody>
  </table>
  <p class="exp-table-caption">
    <span class="lang-en"><strong>Table 2.</strong> Mix-weighted held-out validation scores across all 12 settings (best per row bold; Mean computed over all 12 settings).</span>
    <span class="lang-zh"><strong>表 2.</strong> 全部 12 组 setting 的 mix-weighted held-out validation score（每行最高加粗；Mean 为全部 12 组均值）。</span>
  </p>
</div>

<div class="takeaway-box">
  <div class="lang-en" markdown="1">
  **Takeaway 1 — Buffer scheduling is fundamentally a trade-off between selection bias (fairness) and staleness.** Both shift the effective training gradient away from the target gradient, and we do not know a priori which one dominates in a given regime. Table 2 illustrates one extreme: **FIFO (0.531)** is strictly fair with minimal selection bias, yet lags far behind due to high staleness. **Windowed FIFO (0.535)**, the scheduler used for MiniMax-M2, stays at FIFO's level (above it on 4 of 12 settings, below on 7). Once we protect between-workload fairness and move away from FIFO's staleness extreme, even **Workload-fair Random (0.599)** captures most of the gain.
  </div>
  <div class="lang-zh" markdown="1">
  **Takeaway 1 — 本质上是 selection bias（fairness）和 staleness 之间的 trade-off。** 这两个因素共同决定了实际训练 gradient 的偏移，而我们在不同的 regime 下并不事先知道哪一边更关键。表 2 直接体现了其中一个极端：**FIFO（0.531）** 几乎严格 fair、selection bias 最小，却因 staleness 过高明显落后；MiniMax-M2 使用的 **Windowed FIFO（0.535）** 与 FIFO 持平（12 组里 4 组更高、7 组更低）；只要保证 between-workload fairness 并避开 FIFO 的极端 staleness，哪怕最简单的 **Workload-fair Random（0.599）** 就已经拿到了大部分收益。
  </div>
</div>

### Learning Curves

<div class="lang-en" markdown="1">
Use the controls below to inspect **Training reward** or **Trained staleness** (median with P25–P75 bands) across all 12 settings, per workload, and across three x-axes (**training steps**, **generated prompt groups**, or **wall-clock time**).
</div>

<div class="lang-zh" markdown="1">
可以在下方切换全部 12 组 setting、**Total** 与各 workload、**Training reward** 与 **Trained staleness**（median + P25–P75 阴影带），以及三种横轴（**Training steps**、**Generated rollouts**、**Wall-clock time**）：
</div>

<div class="curve-explorer" id="setting-explorer">
  <div class="cc-frame">
    <img id="se-fallback" class="cc-single-img" src="/assets/img/blog/fairness-async-rl/curve-s1-0.svg?v=5" alt="Setting 1 — Total training reward">
    <svg id="se-svg" class="cc-single-img" viewBox="0 0 760 430" style="display:none;" role="img" aria-label="Interactive learning curves"></svg>
  </div>
  <div class="curve-controls">
    <div class="ctrl-row">
      <span class="ctrl-label"><span class="lang-en">Setting</span><span class="lang-zh">配置</span></span>
      <div class="seg-group seg-setting" role="tablist" aria-label="Select experimental setting">
        <button type="button" class="seg-btn active" data-setting="s1">1</button>
        <button type="button" class="seg-btn" data-setting="s2">2</button>
        <button type="button" class="seg-btn" data-setting="s3">3</button>
        <button type="button" class="seg-btn" data-setting="s4">4</button>
        <button type="button" class="seg-btn" data-setting="s5">5</button>
        <button type="button" class="seg-btn" data-setting="s6">6</button>
        <button type="button" class="seg-btn" data-setting="s7">7</button>
        <button type="button" class="seg-btn" data-setting="s8">8</button>
        <button type="button" class="seg-btn" data-setting="s9">9</button>
        <button type="button" class="seg-btn" data-setting="s10">10</button>
        <button type="button" class="seg-btn" data-setting="s11">11</button>
        <button type="button" class="seg-btn" data-setting="s12">12</button>
      </div>
    </div>
    <div class="ctrl-row">
      <span class="ctrl-label"><span class="lang-en">Workload</span><span class="lang-zh">任务</span></span>
      <div class="seg-group" id="se-tabs" role="tablist" aria-label="Select workload"></div>
    </div>
    <div class="ctrl-row">
      <span class="ctrl-label"><span class="lang-en">Metric</span><span class="lang-zh">指标</span></span>
      <div class="seg-group seg-metric" role="tablist" aria-label="Select metric">
        <button type="button" class="seg-btn active" data-metric="reward"><span class="lang-en">Training reward</span><span class="lang-zh">训练 reward</span></button>
        <button type="button" class="seg-btn" data-metric="staleness"><span class="lang-en">Trained staleness</span><span class="lang-zh">训练 staleness</span></button>
      </div>
    </div>
    <div class="ctrl-row">
      <span class="ctrl-label"><span class="lang-en">X-axis</span><span class="lang-zh">横轴</span></span>
      <div class="seg-group seg-xaxis" role="tablist" aria-label="Select x-axis alignment">
        <button type="button" class="seg-btn active" data-xaxis="step"><span class="lang-en">Training steps</span><span class="lang-zh">训练步数</span></button>
        <button type="button" class="seg-btn" data-xaxis="gen"><span class="lang-en">Generated rollouts</span><span class="lang-zh">相同生成量</span></button>
        <button type="button" class="seg-btn" data-xaxis="time"><span class="lang-en">Wall-clock time</span><span class="lang-zh">相同耗时</span></button>
      </div>
    </div>
  </div>
  <div class="cc-caption">
    <span class="lang-en"><strong>Figure 7.</strong> Training reward (50-step bins) and trained staleness (median line with P25–P75 interquartile band) across all 12 settings, aligned by training steps, generated prompt groups (×8 trajectories), or elapsed wall-clock time.</span>
    <span class="lang-zh"><strong>图 7.</strong> 全部 12 组 setting 的 training reward（每 50 步均值）与 trained staleness（median 曲线及 P25–P75 阴影带），支持按 training steps、generated prompt groups（每组 8 条 trajectories）或 wall-clock time 对齐。</span>
  </div>
  <div class="setting-insight">
    <span class="lang-en" id="se-note-en"><strong>Setting 1 (Base Mix, Qwen3-0.6B):</strong> FIFO is clearly the slowest because fast-returning Countdown waits behind older rollouts; Ours finishes highest.</span>
    <span class="lang-zh" id="se-note-zh"><strong>Setting 1（Base Mix，Qwen3-0.6B）：</strong> FIFO 明显最慢，差距主要来自返回最快的 Countdown 被旧 rollouts 阻塞；Ours 最终最高。</span>
  </div>
</div>

<div class="takeaway-box">
  <div class="lang-en" markdown="1">
  **Takeaway 2 — Moving away from FIFO, the gain from lower staleness outweighs the cost of evicted rollouts.** Both global FIFO (0.531) and Workload-fair FIFO (0.534) fall behind once staleness climbs past ~200 versions. Generating at ~1.4× evicts ~25–30% of stale trajectories, yet switching the x-axis above to **Generated rollouts** or **Wall-clock time** makes the trade-off clear: even at matched generated rollouts (with fewer trainer steps), Ours stays clearly ahead of FIFO and reaches the budget faster.
  </div>
  <div class="lang-zh" markdown="1">
  **Takeaway 2 — 离开 FIFO 极端时，降低 staleness 的收益远大于 evict 掉部分 rollouts 的代价。** 无论是全局 FIFO（0.531）还是 Workload-fair FIFO（0.534），在 12 组 setting 上都因 staleness 积累到 200+ policy versions 而明显落后。1.4× 的 generation 确实会 evict 约 25%–30% 的 stale trajectories，但将上方横轴切到 **Generated rollouts** 或 **Wall-clock time** 可以看到：即使对齐到相同的生成量（此时 Ours 训练的 steps 更少），Ours 依然明显领先 FIFO，且达到相同预算的 wall-clock time 更短。
  </div>
</div>

### Staleness & Within-Workload Fairness

<div class="lang-en" markdown="1">
To see how each scheduler trades off freshness against within-workload fairness, we split each workload's finished trajectories into fast, middle, and slow thirds by return time, and check two numbers: the mean staleness of trained samples, and how much of the slowest third actually gets trained relative to its arrival share (1.00 means perfectly proportional).
</div>

<div class="lang-zh" markdown="1">
为了看清不同 scheduler 如何在 freshness 与 within-workload fairness 之间做 trade-off，我们将每个 workload 完成的 trajectories 按 return time 均分为 fast / middle / slow 三段，分别统计被训练 trajectories 的平均 staleness（policy versions），以及最慢三分之一 trajectories 的 trained / arrived 占比（1.00 表示完全按比例）。
</div>

<div class="fig-pair-legend" aria-label="Legend for Figures 8 and 9">
  <span class="leg-item leg-ours"><span class="leg-line thick" style="color:#B8005F;"></span>Ours</span>
  <span class="leg-item"><span class="leg-line dashed" style="color:#D4881C;"></span>Workload-fair LIFO</span>
  <span class="leg-item"><span class="leg-line" style="color:#2C6BA0;"></span>Workload-fair Random</span>
  <span class="leg-item"><span class="leg-line" style="color:#4E4C52;"></span>FIFO</span>
  <span class="leg-sep" aria-hidden="true">|</span>
  <span style="display:inline-flex;align-items:center;gap:0.9rem;white-space:nowrap;">
    <span class="leg-item leg-shape">● S5</span>
    <span class="leg-item leg-shape">◆ S6</span>
  </span>
</div>
<div class="fairness-fig-pair">
  <figure class="fairness-figure">
    <img src="/assets/img/blog/fairness-async-rl/fig8a-staleness-tercile.svg?v=2" alt="Trained staleness across fast, middle, and slow speed terciles in Setting 5.">
    <figcaption>
      <span class="lang-en"><strong>Figure 8.</strong> Trained staleness across return-speed terciles in Setting 5 (Qwen3.5-2B).</span>
      <span class="lang-zh"><strong>图 8.</strong> Setting 5（Qwen3.5-2B）中 fast、middle、slow 三段 trajectories 被训练时的平均 staleness。</span>
    </figcaption>
  </figure>
  <figure class="fairness-figure">
    <img src="/assets/img/blog/fairness-async-rl/fig8b-freshness-fairness.svg?v=2" alt="Freshness versus slow-trajectory fairness trade-off across Settings 5 and 6.">
    <figcaption>
      <span class="lang-en"><strong>Figure 9.</strong> Freshness–fairness trade-off across Settings 5 and 6; Ours matches LIFO's freshness while recovering slow-trajectory share.</span>
      <span class="lang-zh"><strong>图 9.</strong> Setting 5 与 6 的 freshness–fairness trade-off：Ours 保持与 LIFO 相当的 freshness，同时显著恢复慢 trajectories 的占比。</span>
    </figcaption>
  </figure>
</div>

<div class="metric-strip" aria-label="Setting 5 freshness and slow-trajectory retention">
  <div class="metric-box accent">
    <div class="metric-label">Ours (Setting 5)</div>
    <div class="metric-val">36–65 <span style="font-size:0.8rem;font-weight:400;">ver. old</span></div>
    <div class="metric-sub">
      <span class="lang-en"><strong>74%</strong> slow-trajectory share trained — fresh and balanced</span>
      <span class="lang-zh">慢 trajectories 的 trained / arrived 占比为 <strong>74%</strong> —— 兼顾 freshness 与 fairness</span>
    </div>
  </div>
  <div class="metric-box">
    <div class="metric-label">Workload-fair LIFO</div>
    <div class="metric-val">33–65 <span style="font-size:0.8rem;font-weight:400;">ver. old</span></div>
    <div class="metric-sub">
      <span class="lang-en">Only <strong>55%</strong> slow-trajectory share trained — drops slow rollouts</span>
      <span class="lang-zh">慢 trajectories 占比仅 <strong>55%</strong> —— 明显偏向短快 trajectories</span>
    </div>
  </div>
  <div class="metric-box">
    <div class="metric-label">Workload-fair Random</div>
    <div class="metric-val">114–130 <span style="font-size:0.8rem;font-weight:400;">ver. old</span></div>
    <div class="metric-sub">
      <span class="lang-en">2–3× staler batches on average</span>
      <span class="lang-zh">训练 batch 的平均 staleness 高出 2–3×</span>
    </div>
  </div>
</div>

<div class="lang-en" markdown="1">
The trade-off on Settings 5 and 6 is easy to read. **FIFO** keeps exact proportionality (1.00), but trains on very stale data (~180–250 versions old). **Workload-fair Random** cuts staleness roughly in half, yet stays 2–3× staler than LIFO (103–130 vs. 26–65). **Workload-fair LIFO** gets the freshest batches, but drops almost half of the slow trajectories (0.55–0.66). **Ours** matches LIFO's freshness (33–65 versions) while bringing slow-trajectory representation back up to 0.74 (Setting 5) and 0.88 (Setting 6).
</div>

<div class="lang-zh" markdown="1">
Setting 5 和 6 上的 trade-off 很清晰。**FIFO** 保持了完全公平（1.00），但代价是极高的 staleness（~180–250 policy versions）。**Workload-fair Random** 将 staleness 减半，但仍比 LIFO 旧 2–3×（103–130 对 26–65）。**Workload-fair LIFO** 的 batch 最 fresh，但把慢 trajectories 的训练占比压低到 0.55–0.66。**Ours** 保持了与 LIFO 相当的 freshness（33–65 versions），同时把慢 trajectories 的占比恢复到 0.74（Setting 5）和 0.88（Setting 6）。
</div>

<div class="takeaway-box">
  <div class="lang-en" markdown="1">
  **Takeaway 3 — LIFO is the opposite extreme; between the two extremes, shrinking staleness further has regime-dependent gains.** Hard LIFO (0.595) minimizes staleness at the cost of heavy selection bias (destabilizing Search-QA in Setting 2), while **Ours (0.610)** uses clustering + Soft LIFO to keep both freshness and fairness. Still, compared to **Workload-fair Random (0.599)**, cutting staleness from ~100 to ~10–40 helps clearly at 0.6B/2B but less at 4B/9B—**avoiding both extremes matters more than pushing either axis to zero.**
  </div>
  <div class="lang-zh" markdown="1">
  **Takeaway 3 — LIFO 是另一个极端；避开两个极端后，继续降 staleness 的收益取决于 regime。** Hard LIFO（0.595）把 staleness 压到最低，但 selection bias 太大（Setting 2 Search-QA 甚至不稳定）；**Ours（0.610）** 靠 clustering + Soft LIFO 同时保住了低 staleness 和 fairness。不过对比 **Workload-fair Random（0.599）** 可见，把 staleness 从 ~100 压到 ~10–40 在 0.6B/2B 上增益更明显，在 4B/9B 上差距不大——**避开两个极端往往比把单一维度推到极致更关键。**
  </div>
</div>

<div class="takeaway-box">
  <div class="lang-en" markdown="1">
  **Takeaway 4 — The same trade-off holds across model sizes, families, and domains.** Across **0.6B, 2B, 4B, and 9B**, across **Qwen3** and **Qwen3.5**, and across mixtures spanning math, search, games, web navigation, and multi-turn **SWE** (Settings 7, 10, and 12), the cost of FIFO's staleness, the risk of hard LIFO's selection bias, and the strength of Workload-fair Random and Ours appear consistently.
  </div>
  <div class="lang-zh" markdown="1">
  **Takeaway 4 — 同样的 trade-off 在不同 model size、family 和 domain 上都成立。** 从 **0.6B、2B、4B 到 9B**，跨越 **Qwen3** 和 **Qwen3.5**，以及从 Math、Search、Game、Web 到 multi-turn **SWE**（Setting 7、10、12）的各类 mix，FIFO 的高 staleness 代价、硬 LIFO 的 selection bias 风险，以及 Workload-fair Random 和 Ours 的优势都保持一致。
  </div>
</div>

### Ablations

<div class="lang-en" markdown="1">
Table 3 removes one component of the scheduler at a time on the six larger settings (7&ndash;12). Each cell is a single run at 1,000 training steps, and run-to-run differences of 0.02&ndash;0.05 are normal at this scale, so only consistent patterns should be read.
</div>

<div class="lang-zh" markdown="1">
表 3 在较大的六组 setting（7&ndash;12）上每次去掉 scheduler 的一个组件。每个格子都是单次 run 在 1,000 训练步的结果；这个规模下 run 之间相差 0.02&ndash;0.05 很常见，所以只应该读一致出现的规律。
</div>

<div class="exp-table-card">
  <table class="exp-table">
    <thead>
      <tr>
        <th class="nowrap">Setting</th>
        <th class="num col-ours">Ours</th>
        <th class="num">Hard LIFO<br>in cluster</th>
        <th class="num">No quota<br>waiting</th>
        <th class="num">No<br>clustering</th>
        <th class="num">No<br>eviction</th>
        <th class="num">No clustering,<br>no eviction</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td class="nowrap">7</td>
        <td class="num col-ours">0.678</td>
        <td class="num">0.713</td>
        <td class="num"><strong>0.730</strong></td>
        <td class="num">0.677</td>
        <td class="num">0.681</td>
        <td class="num">0.701</td>
      </tr>
      <tr>
        <td class="nowrap">8</td>
        <td class="num col-ours"><strong>0.734</strong></td>
        <td class="num">0.731</td>
        <td class="num">0.720</td>
        <td class="num">0.690</td>
        <td class="num">0.686</td>
        <td class="num">0.694</td>
      </tr>
      <tr>
        <td class="nowrap">9</td>
        <td class="num col-ours">0.663</td>
        <td class="num">0.680</td>
        <td class="num">0.691</td>
        <td class="num">0.622</td>
        <td class="num">0.662</td>
        <td class="num"><strong>0.703</strong></td>
      </tr>
      <tr>
        <td class="nowrap">10</td>
        <td class="num col-ours">0.772</td>
        <td class="num"><strong>0.782</strong></td>
        <td class="num">0.769</td>
        <td class="num">0.745</td>
        <td class="num">0.751</td>
        <td class="num">0.739</td>
      </tr>
      <tr>
        <td class="nowrap">11</td>
        <td class="num col-ours">0.747</td>
        <td class="num">0.746</td>
        <td class="num"><strong>0.762</strong></td>
        <td class="num">0.736</td>
        <td class="num">0.752</td>
        <td class="num">0.752</td>
      </tr>
      <tr>
        <td class="nowrap">12</td>
        <td class="num col-ours">0.784</td>
        <td class="num"><strong>0.804</strong></td>
        <td class="num">0.799</td>
        <td class="num">0.776</td>
        <td class="num">0.782</td>
        <td class="num">0.783</td>
      </tr>
    </tbody>
  </table>
  <p class="exp-table-caption">
    <span class="lang-en"><strong>Table 3.</strong> Component ablations on Settings 7&ndash;12 (mix-weighted held-out validation score, single runs, best per row bold). "No quota waiting" never waits for a slow workload, so workloads are trained in proportion to their arrivals.</span>
    <span class="lang-zh"><strong>表 3.</strong> Setting 7&ndash;12 上的组件消融（mix-weighted held-out validation score，单次 run，每行最高加粗）。"No quota waiting" 不等待慢的 workload，各 workload 按到达比例被训练。</span>
  </p>
</div>

<div class="lang-en" markdown="1">
**Removing clustering is the only change that never raises the score** (lower by 0.001&ndash;0.044 in all six settings). The other components are not separated from the full method at this sample size: hard LIFO inside a cluster, dropping the quota wait, and dropping eviction are each within noise of Ours, and hard LIFO is nominally higher on all three SWE settings (7, 10, 12). In other words, the score gain comes from between-workload fairness; the within-workload part shows up in the mechanism metrics above (slow-trajectory share), not yet in the final score.
</div>

<div class="lang-zh" markdown="1">
**去掉 clustering 是唯一一个从不升分的改动**（六组 setting 上都更低，低 0.001&ndash;0.044）。其余组件在当前样本量下与完整方法分不开：cluster 内改用 hard LIFO、不做 quota 等待、不做 eviction，都在 Ours 的噪声范围内，其中 hard LIFO 在三组含 SWE 的 setting（7、10、12）上名义上还略高。换句话说，分数上的提升来自 between-workload fairness；within-workload 这一部分目前体现在上文的机制指标（慢 trajectories 的占比）上，还没有体现在最终分数上。
</div>

<div class="lang-en" markdown="1">
We also ran a first test of the importance-sampling idea in the next section: take the "No quota waiting" variant and multiply each workload's advantages by $$p_j / \hat{p}_j$$ (clipped to $$[0.5, 2]$$).
</div>

<div class="lang-zh" markdown="1">
我们还对下一节里的 importance sampling 想法做了初步测试：在 "No quota waiting" 的基础上，把每个 workload 的 advantage 乘以 $$p_j / \hat{p}_j$$（裁剪到 $$[0.5, 2]$$）。
</div>

<div class="exp-table-card">
  <table class="exp-table">
    <thead>
      <tr>
        <th class="nowrap">Setting</th>
        <th class="num">No quota waiting</th>
        <th class="num">No quota waiting<br>+ advantage reweighting</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td class="nowrap">6</td>
        <td class="num"><strong>0.608</strong></td>
        <td class="num">0.592</td>
      </tr>
      <tr>
        <td class="nowrap">7</td>
        <td class="num"><strong>0.730</strong></td>
        <td class="num">0.690</td>
      </tr>
      <tr>
        <td class="nowrap">8</td>
        <td class="num">0.720</td>
        <td class="num"><strong>0.738</strong></td>
      </tr>
      <tr>
        <td class="nowrap">9</td>
        <td class="num"><strong>0.691</strong></td>
        <td class="num">0.637</td>
      </tr>
      <tr>
        <td class="nowrap">10</td>
        <td class="num"><strong>0.769</strong></td>
        <td class="num">0.753</td>
      </tr>
      <tr class="midrule row-summary">
        <td class="nowrap">Mean</td>
        <td class="num"><strong>0.704</strong></td>
        <td class="num">0.682</td>
      </tr>
    </tbody>
  </table>
  <p class="exp-table-caption">
    <span class="lang-en"><strong>Table 4.</strong> Advantage reweighting on top of "No quota waiting" (single runs, 1,000 steps). No consistent gain: one setting improves by 0.018, four get worse. Over all 33 cells we ran with reweighting (on Ours, on "No quota waiting", and on "No clustering"), the mean change is &minus;0.018 (13 higher, 20 lower); where we logged the weights (Settings 4, 6, 7, 12) they stayed within 2% of 1, because the batches are already close to the target mix.</span>
    <span class="lang-zh"><strong>表 4.</strong> 在 "No quota waiting" 上加 advantage reweighting（单次 run，1,000 步）。没有一致的提升：一组高 0.018，四组变低。我们一共跑了 33 个带 reweighting 的格子（加在 Ours、"No quota waiting"、"No clustering" 上），平均变化为 &minus;0.018（13 个更高，20 个更低）；在记录了权重的 setting（4、6、7、12）上，权重始终在 1 的 2% 以内，因为 batch 本来就很接近目标配比。</span>
  </p>
</div>


### Robustness and Data Efficiency

<div class="lang-en" markdown="1">
Final scores of the workload-fair schedulers sit close together, so the mean in Table 2 hides where they differ. Two other views of the same runs (first run of every cell, single runs, all 12 settings) separate them. Table 5 measures **regret**: a scheduler's score minus the best of the seven schedulers in that setting. Table 6 reads the **training-reward curve** against the number of groups trained (training reward, not validation). Table 7 looks at the worst-off workload.
</div>

<div class="lang-zh" markdown="1">
几种 workload-fair scheduler 的最终分数很接近，表 2 的均值看不出它们差在哪。用同一批 run（每个格子的第一次 run，单次 run，全部 12 组 setting）换两个角度看，差别就出来了。表 5 看 **regret**：一个 scheduler 的分数减去该 setting 下七种 scheduler 里最好的那个。表 6 看**训练 reward 曲线**随已训练 group 数的变化（是训练 reward，不是 validation）。表 7 看最吃亏的 workload。
</div>

<div class="exp-table-card">
  <table class="exp-table">
    <thead>
      <tr>
        <th class="nowrap">Scheduler</th>
        <th class="num">Mean regret<br>(end)</th>
        <th class="num">Worst regret<br>(end)</th>
        <th class="num">Mean regret<br>(half budget)</th>
        <th class="num">Within 0.02<br>of the best</th>
        <th class="num">Below<br>FIFO</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td class="nowrap">FIFO</td>
        <td class="num">&minus;0.086</td>
        <td class="num">&minus;0.169</td>
        <td class="num">&minus;0.094</td>
        <td class="num">1 / 12</td>
        <td class="num">&ndash;</td>
      </tr>
      <tr>
        <td class="nowrap">Windowed FIFO</td>
        <td class="num">&minus;0.083</td>
        <td class="num">&minus;0.164</td>
        <td class="num">&minus;0.087</td>
        <td class="num">1 / 12</td>
        <td class="num">8 / 12</td>
      </tr>
      <tr>
        <td class="nowrap">Random</td>
        <td class="num">&minus;0.050</td>
        <td class="num">&minus;0.141</td>
        <td class="num">&minus;0.050</td>
        <td class="num">4 / 12</td>
        <td class="num">3 / 12</td>
      </tr>
      <tr>
        <td class="nowrap">W-fair FIFO</td>
        <td class="num">&minus;0.084</td>
        <td class="num">&minus;0.194</td>
        <td class="num">&minus;0.075</td>
        <td class="num">1 / 12</td>
        <td class="num">6 / 12</td>
      </tr>
      <tr>
        <td class="nowrap">W-fair Random</td>
        <td class="num">&minus;0.019</td>
        <td class="num">&minus;0.076</td>
        <td class="num">&minus;0.041</td>
        <td class="num">7 / 12</td>
        <td class="num">1 / 12</td>
      </tr>
      <tr>
        <td class="nowrap">W-fair LIFO</td>
        <td class="num">&minus;0.023</td>
        <td class="num">&minus;0.067</td>
        <td class="num">&minus;0.027</td>
        <td class="num">8 / 12</td>
        <td class="num">1 / 12</td>
      </tr>
      <tr>
        <td class="nowrap">Ours</td>
        <td class="num"><strong>&minus;0.010</strong></td>
        <td class="num"><strong>&minus;0.041</strong></td>
        <td class="num"><strong>&minus;0.011</strong></td>
        <td class="num"><strong>10 / 12</strong></td>
        <td class="num"><strong>0 / 12</strong></td>
      </tr>
    </tbody>
  </table>
  <p class="exp-table-caption">
    <span class="lang-en"><strong>Table 5.</strong> Regret against the best scheduler of each setting (0 = best; single runs). Ours is the best or within 0.02 of the best in 10 of 12 settings, is never below FIFO, and its worst case is &minus;0.041; every other scheduler has a setting where it trails by 0.07 or more.</span>
    <span class="lang-zh"><strong>表 5.</strong> 相对每组 setting 最好 scheduler 的 regret（0 表示最好；单次 run）。Ours 在 12 组里有 10 组是最好或与最好相差 0.02 以内，没有一组低于 FIFO，最差也只落后 0.041；其他 scheduler 都至少有一组落后 0.07 以上。</span>
  </p>
</div>

<div class="exp-table-card">
  <table class="exp-table">
    <thead>
      <tr>
        <th class="nowrap">Scheduler</th>
        <th class="num">Area under the curve<br>(relative to the best)</th>
        <th class="num">Lowest relative area<br>(its setting)</th>
        <th class="num">Settings with<br>the largest area</th>
        <th class="num">Settings reaching 90%<br>of the best final reward</th>
        <th class="num">Share of the budget<br>needed for 90% (median)</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td class="nowrap">FIFO</td>
        <td class="num">0.839</td>
        <td class="num">0.66 (1)</td>
        <td class="num">0 / 12</td>
        <td class="num">5 / 12</td>
        <td class="num">0.94</td>
      </tr>
      <tr>
        <td class="nowrap">Windowed FIFO</td>
        <td class="num">0.844</td>
        <td class="num">0.71 (5)</td>
        <td class="num">0 / 12</td>
        <td class="num">2 / 12</td>
        <td class="num">0.89</td>
      </tr>
      <tr>
        <td class="nowrap">Random</td>
        <td class="num">0.908</td>
        <td class="num">0.82 (7)</td>
        <td class="num">0 / 12</td>
        <td class="num">9 / 12</td>
        <td class="num">0.82</td>
      </tr>
      <tr>
        <td class="nowrap">W-fair FIFO</td>
        <td class="num">0.860</td>
        <td class="num">0.74 (6)</td>
        <td class="num">0 / 12</td>
        <td class="num">4 / 12</td>
        <td class="num">1.00</td>
      </tr>
      <tr>
        <td class="nowrap">W-fair Random</td>
        <td class="num">0.945</td>
        <td class="num">0.87 (7)</td>
        <td class="num">1 / 12</td>
        <td class="num">12 / 12</td>
        <td class="num">0.82</td>
      </tr>
      <tr>
        <td class="nowrap">W-fair LIFO</td>
        <td class="num">0.962</td>
        <td class="num">0.89 (3)</td>
        <td class="num">1 / 12</td>
        <td class="num">12 / 12</td>
        <td class="num">0.78</td>
      </tr>
      <tr>
        <td class="nowrap">Ours</td>
        <td class="num"><strong>0.995</strong></td>
        <td class="num"><strong>0.95 (2)</strong></td>
        <td class="num"><strong>10 / 12</strong></td>
        <td class="num"><strong>12 / 12</strong></td>
        <td class="num"><strong>0.62</strong></td>
      </tr>
    </tbody>
  </table>
  <p class="exp-table-caption">
    <span class="lang-en"><strong>Table 6.</strong> Learning speed from the training-reward curve (reward of the rollouts sampled by the current policy, workloads weighted by the mix proportions; single runs). Ours has the largest area in 10 of 12 settings, never falls below 0.95 of the best (FIFO drops to 0.66), and reaches 90% of the best final reward with 62% of the budget, against 78&ndash;82% for W-fair LIFO and W-fair Random.</span>
    <span class="lang-zh"><strong>表 6.</strong> 从训练 reward 曲线看学习速度（当前 policy 采样出的 rollouts 的 reward，各 workload 按 mix 比例加权；单次 run）。Ours 在 12 组里有 10 组曲线下面积最大，最差的一组也有最好 scheduler 的 0.95（FIFO 最低到 0.66），用 62% 的预算就达到最好最终 reward 的 90%，W-fair LIFO 和 W-fair Random 需要 78&ndash;82%。</span>
  </p>
</div>

<div class="lang-en" markdown="1">
Table 7 looks at the **worst-off workload**, which is what fairness is about. For every workload we divide a scheduler's validation score by the best score any of the seven schedulers reaches on that workload in that setting; the worst-off workload is the one with the lowest ratio (1.00 means best on every workload).
</div>

<div class="lang-zh" markdown="1">
表 7 看**最吃亏的 workload**，这才是 fairness 真正关心的。对每个 workload，用一个 scheduler 的 validation 分数除以该 setting 下七种 scheduler 在这个 workload 上的最好分数；比例最低的那个就是最吃亏的 workload（1.00 表示每个 workload 都是最好）。
</div>

<div class="exp-table-card">
  <table class="exp-table">
    <thead>
      <tr>
        <th class="nowrap">Scheduler</th>
        <th class="num">Worst-workload ratio<br>(mean, end)</th>
        <th class="num">Settings with a workload<br>below 0.8 of the best</th>
        <th class="num">Below 0.5<br>of the best</th>
        <th class="num">Single worst case<br>(workload, setting)</th>
        <th class="num">Worst-workload ratio<br>(mean, half budget)</th>
        <th class="num">Below 0.5<br>(half budget)</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td class="nowrap">FIFO</td>
        <td class="num">0.67</td>
        <td class="num">10 / 12</td>
        <td class="num">2 / 12</td>
        <td class="num">0.24 (Countdown, 1)</td>
        <td class="num">0.58</td>
        <td class="num">5 / 12</td>
      </tr>
      <tr>
        <td class="nowrap">Windowed FIFO</td>
        <td class="num">0.65</td>
        <td class="num">11 / 12</td>
        <td class="num">2 / 12</td>
        <td class="num">0.44 (Sokoban, 4)</td>
        <td class="num">0.56</td>
        <td class="num">4 / 12</td>
      </tr>
      <tr>
        <td class="nowrap">Random</td>
        <td class="num">0.75</td>
        <td class="num">6 / 12</td>
        <td class="num">1 / 12</td>
        <td class="num">0.48 (Sokoban, 6)</td>
        <td class="num">0.72</td>
        <td class="num">2 / 12</td>
      </tr>
      <tr>
        <td class="nowrap">W-fair FIFO</td>
        <td class="num">0.69</td>
        <td class="num">8 / 12</td>
        <td class="num">1 / 12</td>
        <td class="num">0.41 (Sokoban, 4)</td>
        <td class="num">0.66</td>
        <td class="num">2 / 12</td>
      </tr>
      <tr>
        <td class="nowrap">W-fair Random</td>
        <td class="num">0.84</td>
        <td class="num">4 / 12</td>
        <td class="num">0 / 12</td>
        <td class="num">0.67 (Countdown, 3)</td>
        <td class="num">0.76</td>
        <td class="num">1 / 12</td>
      </tr>
      <tr>
        <td class="nowrap">W-fair LIFO</td>
        <td class="num">0.79</td>
        <td class="num">4 / 12</td>
        <td class="num">1 / 12</td>
        <td class="num">0.28 (Search-QA, 2)</td>
        <td class="num">0.74</td>
        <td class="num">2 / 12</td>
      </tr>
      <tr>
        <td class="nowrap">Ours</td>
        <td class="num"><strong>0.87</strong></td>
        <td class="num"><strong>3 / 12</strong></td>
        <td class="num"><strong>0 / 12</strong></td>
        <td class="num"><strong>0.68 (Countdown, 2)</strong></td>
        <td class="num"><strong>0.81</strong></td>
        <td class="num"><strong>0 / 12</strong></td>
      </tr>
    </tbody>
  </table>
  <p class="exp-table-caption">
    <span class="lang-en"><strong>Table 7.</strong> The worst-off workload of each scheduler, relative to the best scheduler on that workload (validation avg@16; single runs). FIFO leaves some workload below 0.8 of the best in 10 of 12 settings; in Setting 1 its Countdown score is 0.142 against 0.594. Ours never has a workload below half of the best, at the end or at half budget, but it is not free of weak spots: Countdown in Setting 2 (0.397 against 0.587) and Sokoban in Settings 3 and 7 are below 0.8. Ratios on low-scoring workloads move a lot for a small absolute change.</span>
    <span class="lang-zh"><strong>表 7.</strong> 每种 scheduler 最吃亏的 workload，相对该 workload 上最好的 scheduler（validation avg@16；单次 run）。FIFO 在 12 组里有 10 组存在低于最好 0.8 的 workload；Setting 1 里它的 Countdown 只有 0.142，最好是 0.594。Ours 无论训练结束还是一半预算时，都没有 workload 低于最好的一半；但它也有弱点：Setting 2 的 Countdown（0.397 对 0.587）以及 Setting 3、7 的 Sokoban 低于 0.8。分数本身很低的 workload，绝对值稍有变化，比例就会变动很大。</span>
  </p>
</div>


## Future Discussion

<div class="lang-en" markdown="1">
1. **Stage-dependent trade-off.** The trade-off between selection bias and staleness likely shifts across training stages. Early in training, the policy moves quickly, so a given staleness corresponds to a larger distribution shift; later, as training stabilizes and consecutive policy versions stay closer, the drift represented by staleness likely shrinks, making fairness relatively more important.
2. **Relaxing strict workload fairness via importance sampling.** Here we enforce between-workload fairness directly at the batch-composition level. In practice, however, training batches do not necessarily need to match the target workload ratios strictly: we can allow looser workload proportions in each batch and reweight each workload's advantages via importance sampling ($$p_j / \hat{p}_j$$) to recover an unbiased gradient for the target mixture—trading a bit of variance for less waiting and lower staleness.
{: .recipe-list}
</div>

<div class="lang-zh" markdown="1">
1. **Stage-dependent trade-off.** Selection bias 和 staleness 之间的 trade-off 在训练的不同阶段可能并不相同。训练前期 policy 变化较快，同样的 staleness 对应的 distribution shift 会更大；而当训练趋于平稳时，相邻 policy version 之间的差异变小，staleness 代表的偏差可能也随之变小，此时 fairness 的重要性可能会相对上升。
2. **Importance sampling for workload fairness.** 本文是在 batch 层面直接约束每个 workload 的占比来保证 between-workload fairness。不过，实际训练中 batch 里的 workload 比例并不一定需要严格 fair：我们也可以允许 batch 按更宽松的比例组成，再通过 importance sampling 对不同 workload 的 advantage 做加权修正（乘以 $$p_j / \hat{p}_j$$），在保持目标 mix 梯度无偏的同时，换取更小的等待开销和更低的 staleness。
{: .recipe-list}
</div>

## Citing Us

<div class="lang-en" markdown="1">
Our full paper is coming soon. In the meantime, please cite this blog post if you found it helpful. For discussion, contact <a href="mailto:qmang@berkeley.edu">qmang@berkeley.edu</a>.
</div>

<div class="lang-zh" markdown="1">
完整论文即将发布。如果这篇博客对你有帮助，欢迎引用。如有讨论交流，欢迎联系 <a href="mailto:qmang@berkeley.edu">qmang@berkeley.edu</a>。
</div>

<div class="citation-code-block" markdown="1">

```bibtex
@misc{mang2026fairnessasyncrl,
  title  = {Fairness, Fairness and More Fairness in LLM Async RL},
  author = {Qiuyang Mang and Kunjun Li},
  year   = {2026},
  url    = {https://joyemang33.github.io/blog/2026/fairness-in-async-rl/}
}
```

</div>

## References

<ol class="ref-list">
  <li>Martin Marek and Max Ryabinin (2026). <em>Score Centering Stabilizes Off-policy Reinforcement Learning</em>. <a href="https://arxiv.org/abs/2609.20807">arXiv:2609.20807</a>.</li>
  <li>Chenliang Li, Neiwen Ling, Zijun Wei, and Alfredo Garcia (2026). <em>Where Does Staleness Accumulate? Pool Aware Effective Staleness Control for Asynchronous RL in LLM Post-Training</em>. <a href="https://arxiv.org/abs/2609.36830">arXiv:2609.36830</a>.</li>
  <li>Yihua Zhang (2026). <em>Score Function Centering: Why a Stale Rollout Does Not Have to Be Importance Sampled</em>. <a href="https://normaluhr.github.io/en/p/score-function-centering-kl/">Blog post</a>.</li>
  <li>Yichuan Wang and the TorchTitan Team (2026). <em>Zero-KL RL: Defending Against the Training-Inference Numeric Mismatch in RL (Especially Linear Attention) — and Whether It Helps Async RL</em>. <a href="https://yichuan-w.github.io/blog/GDN-train-inference-mismatch-asyncRL/">Blog post</a>.</li>
</ol>

<script>
  (function () {
    var root = document.getElementById("markdown-content") || document.body;
    var buttons = document.querySelectorAll(".lang-btn[data-set-lang]");
    var onLangChange = null;
    function getLang() {
      return root.getAttribute("data-lang") === "zh" ? "zh" : "en";
    }
    function setLang(lang, persist) {
      if (lang !== "en" && lang !== "zh") lang = "en";
      root.setAttribute("data-lang", lang);
      buttons.forEach(function (btn) {
        var active = btn.getAttribute("data-set-lang") === lang;
        btn.classList.toggle("active", active);
        btn.setAttribute("aria-pressed", active ? "true" : "false");
      });
      if (persist) {
        try { localStorage.setItem("fairness-async-rl-lang", lang); } catch (e) {}
      }
      if (
        window.MathJax &&
        typeof window.MathJax.typesetPromise === "function" &&
        root.querySelectorAll("mjx-container").length === 0
      ) {
        window.MathJax.typesetPromise([root]).catch(function () {});
      }
      if (typeof onLangChange === "function") onLangChange();
    }
    var params = new URLSearchParams(window.location.search);
    var urlLang = params.get("lang");
    var savedLang = null;
    try { savedLang = localStorage.getItem("fairness-async-rl-lang"); } catch (e) {}
    setLang(urlLang || savedLang || "en", false);
    var explorer = document.getElementById("setting-explorer");
    if (explorer) {
      var SETTINGS = {
        s1: {
          tabs: ["Total", "Search-QA", "FrozenLake", "Sokoban", "Countdown"],
          en: "<strong>Setting 1 (Base Mix, Qwen3-0.6B):</strong> FIFO is clearly the slowest because fast-returning Countdown waits behind older rollouts; Ours finishes highest.",
          zh: "<strong>Setting 1（基础混合，Qwen3-0.6B）：</strong> FIFO 明显最慢，差距主要来自返回最快的 Countdown 被旧数据阻塞；我们的方法最终最高。"
        },
        s2: {
          tabs: ["Total", "Search-QA", "WebShop", "Sokoban", "Countdown"],
          en: "<strong>Setting 2 (WebShop Mix, Qwen3-0.6B):</strong> Workload-fair Random and LIFO lead on total score, but on the Search-QA tab Workload-fair LIFO fails to learn Search-QA at all—its total is carried by Countdown.",
          zh: "<strong>Setting 2（替换 WebShop，Qwen3-0.6B）：</strong> Workload-fair Random 与 LIFO 总分最高，但切到 Search-QA 标签可见 Workload-fair LIFO 始终未能学会 Search-QA，总分全靠 Countdown 撑起。"
        },
        s3: {
          tabs: ["Total", "Search-QA", "WebShop", "Sokoban", "Countdown"],
          en: "<strong>Setting 3 (70% Slow Workloads, Qwen3-0.6B):</strong> When slow tasks dominate, methods finish closer together; Ours leads mid-run and end gaps lie within single-run variance.",
          zh: "<strong>Setting 3（慢任务占 70%，Qwen3-0.6B）：</strong> 慢任务占多数时各方法终点较接近；我们的方法在中段领先，最终差距在单次 run 波动内。"
        },
        s4: {
          tabs: ["Total", "GSM8K", "Search-QA", "Sokoban", "Countdown"],
          en: "<strong>Setting 4 (GSM8K, 2,000 steps, Qwen3-0.6B):</strong> Ours learns noticeably faster in the first half—especially on Search-QA and Sokoban—and finishes highest.",
          zh: "<strong>Setting 4（含 GSM8K，2,000 步，Qwen3-0.6B）：</strong> 我们的方法在前半程提速明显（Search-QA 与 Sokoban 最突出），最终依然最高。"
        },
        s5: {
          tabs: ["Total", "Search-QA", "FrozenLake", "Sokoban", "Countdown"],
          en: "<strong>Setting 5 (Base Mix, Qwen3.5-2B):</strong> Mirrors Setting 1 at 2B scale: FIFO trails last while Ours tops the mix (0.657), with the sharpest gains on Sokoban and Countdown.",
          zh: "<strong>Setting 5（基础混合，Qwen3.5-2B）：</strong> 与 Setting 1 结论一致：FIFO 垫底，Ours 登顶（0.657），在 Sokoban 与 Countdown 上提升最大。"
        },
        s6: {
          tabs: ["Total", "Search-QA", "FrozenLake", "Sokoban", "Countdown"],
          en: "<strong>Setting 6 (70% Slow Workloads, Qwen3.5-2B):</strong> Every workload-fair scheduler that avoids oldest-first beats FIFO; Workload-fair Random edges ahead slightly here.",
          zh: "<strong>Setting 6（慢任务占 70%，Qwen3.5-2B）：</strong> 所有避免 oldest-first 的 workload-fair 方法均显著高于 FIFO，此处 Workload-fair Random 略高。"
        },
        s7: {
          tabs: ["Total", "Search-QA", "FrozenLake", "Sokoban", "Countdown", "SWE"],
          en: "<strong>Setting 7 (20% Multi-turn SWE-smith, Qwen3.5-2B):</strong> Ours finishes highest (0.678 vs. 0.525 for FIFO and 0.644 for Workload-fair Random), opening a wide lead across FrozenLake, Sokoban, and Countdown while matching baselines on SWE.",
          zh: "<strong>Setting 7（含 20% 多轮 SWE-smith，Qwen3.5-2B）：</strong> Ours 最终最高（0.678，对比 FIFO 0.525 与 Workload-fair Random 0.644），在 FrozenLake、Sokoban 与 Countdown 上大幅领先，SWE 单项与其他方法持平。"
        },
        s8: {
          tabs: ["Total", "Search-QA", "FrozenLake", "Sokoban", "Countdown"],
          en: "<strong>Setting 8 (Base Mix, Qwen3.5-4B):</strong> Scaling to 4B preserves the ranking: Ours (0.734) and Workload-fair Random (0.731) stay well ahead of FIFO (0.616) and Workload-fair FIFO (0.540), finishing the 24k-group budget nearly an hour faster.",
          zh: "<strong>Setting 8（基础混合，Qwen3.5-4B）：</strong> 扩展到 4B 后排序不变：Ours（0.734）与 Workload-fair Random（0.731）大幅领先 FIFO（0.616）和 Workload-fair FIFO（0.540），且完成 24k 组生成预算比 FIFO 快近一小时。"
        },
        s9: {
          tabs: ["Total", "Search-QA", "FrozenLake", "Sokoban", "Countdown"],
          en: "<strong>Setting 9 (70% Slow Workloads, Qwen3.5-4B):</strong> Every fresher scheduler lands within 0.03 of the others (0.644–0.672) and ~0.10 above FIFO (0.567), while Workload-fair FIFO is lowest (0.539).",
          zh: "<strong>Setting 9（慢任务占 70%，Qwen3.5-4B）：</strong> 所有避免 oldest-first 的方法彼此相差不超过 0.03（0.644–0.672），都比 FIFO（0.567）高约 0.10，Workload-fair FIFO 最低（0.539）。"
        },
        s10: {
          tabs: ["Total", "Search-QA", "FrozenLake", "Sokoban", "Countdown", "SWE"],
          en: "<strong>Setting 10 (20% Multi-turn SWE-smith, Qwen3.5-4B):</strong> Workload-fair Random (0.773), Ours (0.772), and Workload-fair LIFO (0.761) lead FIFO (0.688) and Workload-fair FIFO (0.708), with gains concentrated on Sokoban, Countdown, and Search-QA.",
          zh: "<strong>Setting 10（含 20% 多轮 SWE-smith，Qwen3.5-4B）：</strong> Workload-fair Random（0.773）、Ours（0.772）与 Workload-fair LIFO（0.761）领先 FIFO（0.688）与 Workload-fair FIFO（0.708），提升主要来自 Sokoban、Countdown 与 Search-QA。"
        },
        s11: {
          tabs: ["Total", "Search-QA", "FrozenLake", "Sokoban", "Countdown"],
          en: "<strong>Setting 11 (Base Mix, Qwen3.5-9B):</strong> At 9B scale, Workload-fair Random (0.754), Ours (0.747), and Workload-fair LIFO (0.739) stay well ahead of FIFO (0.689) and Workload-fair FIFO (0.690).",
          zh: "<strong>Setting 11（基础混合，Qwen3.5-9B）：</strong> 在 9B 规模上，Workload-fair Random（0.754）、Ours（0.747）与 Workload-fair LIFO（0.739）依然明显领先 FIFO（0.689）与 Workload-fair FIFO（0.690）。"
        },
        s12: {
          tabs: ["Total", "Search-QA", "FrozenLake", "Sokoban", "Countdown", "SWE"],
          en: "<strong>Setting 12 (20% Multi-turn SWE-smith, Qwen3.5-9B):</strong> Ours and Workload-fair LIFO tie for highest (0.784), followed closely by Workload-fair Random (0.777), ahead of FIFO (0.753) and Random (0.770).",
          zh: "<strong>Setting 12（含 20% 多轮 SWE-smith，Qwen3.5-9B）：</strong> Ours 与 Workload-fair LIFO 并列最高（0.784），Workload-fair Random 紧随其后（0.777），高于 FIFO（0.753）与 Random（0.770）。"
        }
      };
      var SERIES_STYLE = {
        ours:     { label: "Ours",                 color: "#B8005F", width: 2.5,  dash: "",        op: 1.0,  ours: true },
        wf_lifo:  { label: "Workload-fair LIFO",   color: "#D4881C", width: 1.6,  dash: "",        op: 0.92 },
        wf_rand:  { label: "Workload-fair Random", color: "#2C6BA0", width: 1.6,  dash: "",        op: 0.92 },
        fifo:     { label: "FIFO",                 color: "#4E4C52", width: 1.6,  dash: "",        op: 0.90 },
        rand:     { label: "Random",               color: "#1C8C78", width: 1.55, dash: "6 3.5",   op: 0.92 },
        wf_fifo:  { label: "Workload-fair FIFO",   color: "#7E57A8", width: 1.55, dash: "2.5 3.5", op: 0.92 }
      };
      var DRAW_ORDER = ["wf_fifo", "rand", "fifo", "wf_rand", "wf_lifo", "ours"];
      var LEGEND_ORDER = ["ours", "wf_lifo", "wf_rand", "fifo", "rand", "wf_fifo"];
      var curS = "s1";
      var curW = 0;
      var curM = "reward";
      var curX = "step";
      var curveData = null;
      var stalenessData = null;
      var seFallback = document.getElementById("se-fallback");
      var seSvg = document.getElementById("se-svg");
      var seTabs = document.getElementById("se-tabs");
      var seNoteEn = document.getElementById("se-note-en");
      var seNoteZh = document.getElementById("se-note-zh");
      var sBtns = explorer.querySelectorAll(".seg-setting .seg-btn");
      var mBtns = explorer.querySelectorAll(".seg-metric .seg-btn");
      var xBtns = explorer.querySelectorAll(".seg-xaxis .seg-btn");
      function niceStep(maxVal, targetTicks) {
        var candidates = [10, 15, 20, 25, 30, 40, 50, 60, 75, 90, 100, 120, 150, 200];
        for (var i = 0; i < candidates.length; i++) {
          if (Math.ceil(maxVal / candidates[i]) <= targetTicks) return candidates[i];
        }
        return 200;
      }
      function computeYAxis(rawMin, rawMax, isStaleness) {
        var ticks = [];
        if (isStaleness) {
          var topTarget = Math.max(rawMax * 1.05, 10);
          var cands = [5, 10, 15, 20, 25, 40, 50, 60, 75, 100, 120, 150];
          var step = 150;
          for (var i = 0; i < cands.length; i++) {
            if (Math.ceil(topTarget / cands[i]) <= 6) { step = cands[i]; break; }
          }
          var yMaxS = Math.ceil(topTarget / step) * step;
          for (var v = 0; v <= yMaxS + 0.01; v += step) ticks.push(Math.round(v));
          return { yMin: 0, yMax: yMaxS, ticks: ticks };
        }
        if (!(rawMax > rawMin)) {
          return { yMin: 0, yMax: 1.0, ticks: [0, 0.25, 0.5, 0.75, 1.0] };
        }
        var span = Math.max(rawMax - rawMin, 0.06);
        var pad = span * 0.04;
        var loTarget = rawMin < 0.07 ? 0 : Math.max(0, rawMin - pad);
        var hiTarget = Math.min(1.0, rawMax + pad);
        var rcands = [0.02, 0.05, 0.10, 0.15, 0.20, 0.25];
        var chosen = null;
        for (var j = 0; j < rcands.length; j++) {
          var rs = rcands[j];
          var rMin = Math.max(0, Math.floor((loTarget + 1e-9) / rs) * rs);
          var rMax = Math.ceil((hiTarget - 1e-9) / rs) * rs;
          if (rMax > 1.0001 && rawMax <= 1.0001) continue;
          var nInt = Math.round((rMax - rMin) / rs);
          if (nInt >= 3 && nInt <= 6) {
            chosen = { yMin: rMin, yMax: rMax, step: rs, nInt: nInt };
            break;
          }
        }
        if (!chosen) {
          chosen = { yMin: 0, yMax: 1.0, step: 0.25, nInt: 4 };
        }
        for (var k = 0; k <= chosen.nInt; k++) {
          ticks.push(Math.round((chosen.yMin + k * chosen.step) * 100) / 100);
        }
        return { yMin: chosen.yMin, yMax: chosen.yMax, ticks: ticks };
      }
      function renderChart() {
        var isStaleness = curM === "staleness";
        var src = isStaleness ? stalenessData : curveData;
        if (!src || !src[curS]) return;
        var ds = src[curS];
        var lang = getLang();
        var xIdx = curX === "step" ? 0 : (curX === "gen" ? 1 : 2);
        var yIdx = 3 + curW;
        var keys = DRAW_ORDER.filter(function (k) { return !!ds.series[k]; });
        var filtered = {};
        var minY = Infinity;
        var maxY = -Infinity;
        var maxXRaw = 0.0;
        keys.forEach(function (k) {
          var pts = [];
          ds.series[k].forEach(function (row) {
            var xv = row[xIdx];
            var cell = row[yIdx];
            if (xv == null || cell == null) return;
            if (curX === "step" && xv > ds.max_step) return;
            if (curX === "gen" && xv > ds.max_gen_k + 0.5) return;
            if (isStaleness) {
              var p50 = cell[0], p25 = cell[1], p75 = cell[2];
              if (p50 == null || p25 == null || p75 == null) return;
              pts.push([xv, p50, p25, p75]);
              if (p25 < minY) minY = p25;
              if (p75 > maxY) maxY = p75;
            } else {
              pts.push([xv, cell]);
              if (cell < minY) minY = cell;
              if (cell > maxY) maxY = cell;
            }
            if (xv > maxXRaw) maxXRaw = xv;
          });
          filtered[k] = pts;
        });
        if (!isFinite(minY) || !isFinite(maxY)) return;
        var xMax, xTicks, xFmt, xLabel;
        if (curX === "step") {
          xMax = ds.max_step;
          var st = xMax / 4;
          xTicks = [0, st, st * 2, st * 3, xMax];
          xFmt = function (v) { return v.toLocaleString("en-US"); };
          xLabel = lang === "zh" ? "训练步数" : "Training step";
        } else if (curX === "gen") {
          xMax = ds.max_gen_k;
          var gt = xMax / 4;
          xTicks = [0, gt, gt * 2, gt * 3, xMax];
          xFmt = function (v) { return v === 0 ? "0" : (v + "k"); };
          xLabel = lang === "zh" ? "生成 prompt 组数（每组 8 条轨迹）" : "Generated prompt groups (×8 trajectories)";
        } else {
          var dt = niceStep(maxXRaw, 6);
          xMax = Math.ceil(maxXRaw / dt) * dt;
          xTicks = [];
          for (var t = 0; t <= xMax + 0.01; t += dt) xTicks.push(t);
          xFmt = function (v) { return String(v); };
          xLabel = lang === "zh" ? "运行时间（分钟）" : "Wall-clock time (min)";
        }
        var yAxis = computeYAxis(minY, maxY, isStaleness);
        var yMin = yAxis.yMin, yMax = yAxis.yMax, yTicks = yAxis.ticks;
        var px0 = 58, px1 = 736, py0 = 382, py1 = 92;
        var mapX = function (v) { return px0 + (Math.min(v, xMax) / xMax) * (px1 - px0); };
        var mapY = function (v) { return py0 - ((v - yMin) / (yMax - yMin)) * (py0 - py1); };
        var tabName = ds.tabs[curW] || "Total";
        var subName;
        if (isStaleness) {
          var wlPart = tabName === "Total" ? (lang === "zh" ? "Total（全 batch）" : "Total (all trained)") : tabName;
          subName = wlPart + (lang === "zh" ? " · Staleness（中位数与 P25–P75）" : " · Staleness (median & IQR)");
        } else {
          subName = tabName === "Total"
            ? (lang === "zh" ? "Total（按混合比例加权）" : "Total (weighted by the mix)")
            : tabName;
        }
        var titleStr = (lang === "zh" ? ds.title_zh : ds.title_en) + " · " + subName;
        var yLabel = isStaleness
          ? (lang === "zh" ? "训练 staleness（版本数）" : "Trained staleness (versions)")
          : (lang === "zh" ? "训练 reward" : "Training reward");
        var out = [];
        out.push('<defs><linearGradient id="oursWashDyn" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stop-color="#B8005F" stop-opacity="0.09"/><stop offset="100%" stop-color="#B8005F" stop-opacity="0.00"/></linearGradient></defs>');
        out.push('<rect width="760" height="430" fill="#ffffff"/>');
        out.push('<text x="58" y="27" font-size="15" font-weight="600" fill="#1b191b" font-family="\'Source Serif 4\', Georgia, serif">' + titleStr + '</text>');
        // Legend (6 items: 3 on row 1, 3 on row 2)
        var legKeys = LEGEND_ORDER.filter(function (k) { return keys.indexOf(k) !== -1; });
        var legPos = {
          ours:     [58,  48],
          wf_lifo:  [136, 48],
          wf_rand:  [302, 48],
          fifo:     [58,  66],
          rand:     [136, 66],
          wf_fifo:  [302, 66]
        };
        legKeys.forEach(function (k) {
          var st = SERIES_STYLE[k], pos = legPos[k];
          if (!pos) return;
          var dash = st.dash ? ' stroke-dasharray="' + st.dash + '"' : '';
          var fw = st.ours ? ' font-weight="600"' : '';
          var tc = st.ours ? '#B8005F' : '#3a373c';
          out.push('<line x1="' + pos[0] + '" x2="' + (pos[0] + 20) + '" y1="' + pos[1] + '" y2="' + pos[1] + '" stroke="' + st.color + '" stroke-width="' + st.width + '" stroke-linecap="round"' + dash + '/>');
          out.push('<text x="' + (pos[0] + 26) + '" y="' + (pos[1] + 4) + '" font-size="12"' + fw + ' fill="' + tc + '" font-family="\'Source Serif 4\', Georgia, serif">' + st.label + '</text>');
        });
        // Grid & Y ticks
        yTicks.forEach(function (v, i) {
          var y = mapY(v).toFixed(1);
          if (i === 0) {
            out.push('<line x1="' + px0 + '" x2="' + px1 + '" y1="' + y + '" y2="' + y + '" stroke="#3a373c" stroke-width="1.05"/>');
          } else {
            out.push('<line x1="' + px0 + '" x2="' + px1 + '" y1="' + y + '" y2="' + y + '" stroke="#eceae6" stroke-width="0.9" stroke-dasharray="2 3"/>');
          }
          var yTxt = isStaleness ? String(v) : v.toFixed(2);
          out.push('<text x="' + (px0 - 8) + '" y="' + (mapY(v) + 4).toFixed(1) + '" font-size="11.5" fill="#6b686c" text-anchor="end" font-family="\'Source Serif 4\', Georgia, serif">' + yTxt + '</text>');
        });
        // X ticks
        xTicks.forEach(function (v) {
          var x = mapX(v).toFixed(1);
          out.push('<line x1="' + x + '" x2="' + x + '" y1="' + py0 + '" y2="' + (py0 + 4.5) + '" stroke="#8a878c" stroke-width="0.9"/>');
          out.push('<text x="' + x + '" y="' + (py0 + 19) + '" font-size="11.5" fill="#6b686c" text-anchor="middle" font-family="\'Source Serif 4\', Georgia, serif">' + xFmt(v) + '</text>');
        });
        out.push('<text x="' + ((px0 + px1) / 2).toFixed(1) + '" y="' + (py0 + 38) + '" font-size="12" fill="#59565a" text-anchor="middle" font-family="\'Source Serif 4\', Georgia, serif">' + xLabel + '</text>');
        out.push('<text x="16" y="' + ((py0 + py1) / 2).toFixed(1) + '" font-size="12" fill="#59565a" text-anchor="middle" transform="rotate(-90 16 ' + ((py0 + py1) / 2).toFixed(1) + ')" font-family="\'Source Serif 4\', Georgia, serif">' + yLabel + '</text>');
        if (isStaleness) {
          // P25-P75 interquartile bands behind median lines
          DRAW_ORDER.forEach(function (k) {
            var pts = filtered[k];
            if (!pts || pts.length < 2) return;
            var st = SERIES_STYLE[k];
            var hiPath = pts.map(function (p) { return mapX(p[0]).toFixed(1) + "," + mapY(p[3]).toFixed(1); }).join(" L");
            var loPath = pts.slice().reverse().map(function (p) { return mapX(p[0]).toFixed(1) + "," + mapY(p[2]).toFixed(1); }).join(" L");
            var bandOp = st.ours ? "0.16" : "0.075";
            out.push('<path d="M' + hiPath + ' L' + loPath + ' Z" fill="' + st.color + '" fill-opacity="' + bandOp + '" stroke="none"/>');
          });
        } else {
          // Soft wash under primary Ours curve
          var primaryKey = filtered.ours ? "ours" : null;
          if (primaryKey && filtered[primaryKey].length > 1) {
            var pp = filtered[primaryKey];
            var dLine = "M" + pp.map(function (p) { return mapX(p[0]).toFixed(1) + "," + mapY(p[1]).toFixed(1); }).join(" L");
            var areaD = dLine + " L" + mapX(pp[pp.length - 1][0]).toFixed(1) + "," + py0 + " L" + mapX(pp[0][0]).toFixed(1) + "," + py0 + " Z";
            out.push('<path d="' + areaD + '" fill="url(#oursWashDyn)" stroke="none"/>');
          }
        }
        // Curves
        DRAW_ORDER.forEach(function (k) {
          var pts = filtered[k];
          if (!pts || pts.length < 2) return;
          var st = SERIES_STYLE[k];
          var d = "M" + pts.map(function (p) { return mapX(p[0]).toFixed(1) + "," + mapY(p[1]).toFixed(1); }).join(" L");
          var dash = st.dash ? ' stroke-dasharray="' + st.dash + '"' : '';
          out.push('<path d="' + d + '" fill="none" stroke="' + st.color + '" stroke-width="' + st.width + '" stroke-linejoin="round" stroke-linecap="round"' + dash + ' opacity="' + st.op + '"/>');
          if (st.ours) {
            var last = pts[pts.length - 1];
            out.push('<circle cx="' + mapX(last[0]).toFixed(1) + '" cy="' + mapY(last[1]).toFixed(1) + '" r="3.8" fill="' + st.color + '" stroke="#ffffff" stroke-width="1.4"/>');
          }
        });
        seSvg.innerHTML = out.join("");
        seSvg.setAttribute("aria-label", titleStr);
        seSvg.style.display = "block";
        if (seFallback) seFallback.style.display = "none";
      }
      function renderExplorer() {
        var cfg = SETTINGS[curS];
        if (curW >= cfg.tabs.length) curW = 0;
        seNoteEn.innerHTML = cfg.en;
        seNoteZh.innerHTML = cfg.zh;
        sBtns.forEach(function (b) {
          b.classList.toggle("active", b.getAttribute("data-setting") === curS);
        });
        mBtns.forEach(function (b) {
          b.classList.toggle("active", b.getAttribute("data-metric") === curM);
        });
        xBtns.forEach(function (b) {
          b.classList.toggle("active", b.getAttribute("data-xaxis") === curX);
        });
        seTabs.innerHTML = "";
        cfg.tabs.forEach(function (label, idx) {
          var b = document.createElement("button");
          b.type = "button";
          b.className = "seg-btn" + (idx === curW ? " active" : "");
          b.textContent = label;
          b.addEventListener("click", function () {
            curW = idx;
            renderExplorer();
          });
          seTabs.appendChild(b);
        });
        if (curM === "staleness" ? stalenessData : curveData) {
          renderChart();
        } else if (curM === "reward" && seFallback && ["s1","s2","s3","s4","s5","s6"].indexOf(curS) !== -1) {
          seFallback.src = "/assets/img/blog/fairness-async-rl/curve-" + curS + "-" + curW + ".svg?v=5";
        }
      }
      sBtns.forEach(function (b) {
        b.addEventListener("click", function () {
          curS = b.getAttribute("data-setting");
          curW = 0;
          renderExplorer();
        });
      });
      mBtns.forEach(function (b) {
        b.addEventListener("click", function () {
          curM = b.getAttribute("data-metric");
          renderExplorer();
        });
      });
      xBtns.forEach(function (b) {
        b.addEventListener("click", function () {
          curX = b.getAttribute("data-xaxis");
          renderExplorer();
        });
      });
      onLangChange = function () {
        if (curM === "staleness" ? stalenessData : curveData) renderChart();
      };
      renderExplorer();
      fetch("/assets/img/blog/fairness-async-rl/curves-data.json?v=6")
        .then(function (r) { return r.ok ? r.json() : null; })
        .then(function (data) {
          if (data) {
            curveData = data;
            if (curM === "reward") renderChart();
          }
        })
        .catch(function () {});
      fetch("/assets/img/blog/fairness-async-rl/staleness-data.json?v=1")
        .then(function (r) { return r.ok ? r.json() : null; })
        .then(function (data) {
          if (data) {
            stalenessData = data;
            if (curM === "staleness") renderChart();
          }
        })
        .catch(function () {});
    }
    buttons.forEach(function (btn) {
      btn.addEventListener("click", function () {
        setLang(btn.getAttribute("data-set-lang"), true);
      });
    });
  })();
</script>
