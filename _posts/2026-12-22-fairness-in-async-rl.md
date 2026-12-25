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
  .curve-carousel {
    margin: 1.5rem auto 1.75rem;
    max-width: 760px;
  }
  .cc-track {
    display: flex;
    overflow-x: auto;
    scroll-snap-type: x mandatory;
    scrollbar-width: none;
    border: 1px solid var(--global-divider-color, #ececec);
    border-radius: 8px;
    background: #ffffff;
  }
  .cc-track::-webkit-scrollbar { display: none; }
  .cc-slide {
    flex: 0 0 100%;
    min-width: 0;
    scroll-snap-align: start;
  }
  .cc-slide img {
    width: 100%;
    height: auto;
    display: block;
    border-radius: 8px;
  }
  .cc-nav {
    display: flex;
    flex-wrap: wrap;
    align-items: center;
    justify-content: center;
    gap: 0.3rem;
    margin-top: 0.6rem;
  }
  .cc-tab, .cc-arrow {
    border: 1px solid var(--global-divider-color, #dcdcdc);
    background: transparent;
    color: var(--global-text-color-light, #666);
    font-family: inherit;
    font-size: 0.8rem;
    line-height: 1.4;
    padding: 0.15rem 0.65rem;
    border-radius: 999px;
    cursor: pointer;
  }
  .cc-arrow { font-size: 1.05rem; padding: 0 0.6rem; }
  .cc-tab.active {
    background: #B8005F;
    border-color: #B8005F;
    color: #fff;
  }
  .cc-caption {
    margin-top: 0.55rem;
    text-align: center;
    font-size: 0.88rem;
    color: var(--global-text-color-light, #666);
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
</style>

<div class="lang-pill-group" role="group" aria-label="Language switcher">
  <button type="button" class="lang-btn active" data-set-lang="en" aria-pressed="true">English</button>
  <button type="button" class="lang-btn" data-set-lang="zh" aria-pressed="false">中文</button>
</div>

<div class="lang-en" markdown="1">
In LLM post-training, Asynchronous Reinforcement Learning (AsyncRL) is both an optimization algorithm problem and a complex systems design problem. Take the recently popular Score Centering as an example: given a sampler policy $$\mu$$ and a trainer policy $$\pi$$, from an algorithmic perspective we care about eliminating the gradient drift caused by distribution mismatch between the two, thereby reducing the risk of training collapse.

**In a real system, however, does the trajectory distribution actually consumed by the trainer depend only on the sampler policy $$\mu$$?**

In this post, we argue that in many practical LLM post-training settings, **buffer scheduling** in AsyncRL is often an even more important knob: it largely determines what trajectory distribution the trainer actually sees, how off-policy that data is, and how much bias creeps into the optimization objective. And the key to all of this is **fairness**.
</div>

<div class="lang-zh" markdown="1">
在 LLM Post-training 中，Async Reinforcement Learning (AsyncRL) 既是一个优化算法问题，也是一个复杂的系统设计问题。以最近热度很高的 Score Centering 为例，给定 sampler policy $$\mu$$ 和 trainer policy $$\pi$$，我们在算法上关心的是如何消除两者之间的 distribution mismatch 所导致的 gradient drift，降低训练崩塌的风险。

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
  <img src="/assets/img/blog/fairness-async-rl/fig2-fifo-waiting.svg?v=3" alt="SWE starts with an older policy. Math starts later but finishes its rollout first. Both wait in the buffer. FIFO trains SWE first, then Math.">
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
  <img src="/assets/img/blog/fairness-async-rl/fig5-within-workload-bias.svg?v=3" alt="Timeline showing short vs long trajectories from the same prompt and policy: the short rollout finishes and sits in the buffer before batch selection, while the long rollout is still generating.">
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

1. **过期淘汰。** 丢弃 staleness 超过上限 $$k$$ 的 trajectories。
2. **跨 Workload 配额。** 按目标比例 $$p_j$$ 分配配额，允许在 $$[(1-\varepsilon)p_j,\,(1+\varepsilon)p_j]$$ 内小幅浮动，超出则等待慢任务。
3. **Workload 内双特征聚类。** 用标准化的**带符号 advantage** 与**对数生成时间**做 $$K$$-means 聚类，按各簇近期到达占比分配配额。
4. **簇内 Soft LIFO。** 在簇 $$c$$（配额 $$b_c$$）内按新鲜度排序（$$r = 0, 1, \dots$$），以权重 $$w(r) = 2^{-r / h_c}$$（$$h_c = \max(b_c, 1)$$）无放回采样。
{: .recipe-list}
</div>

## Experiments

<div class="lang-en" markdown="1">
**Setup.** Each run uses 4 GPUs: one for the trainer and three for samplers. A training step uses 16 prompts with 8 trajectories each, and trajectories whose staleness exceeds $$k = 256$$ are evicted. Every setting mixes several workloads at a fixed ratio. To mimic real tool and verifier latency, we add a fixed delay to every interaction round (200 s for Search-QA, 100 s for FrozenLake, 90 s for GSM8K, 30 s for Sokoban, none for Countdown and WebShop), so a Countdown trajectory returns in seconds while a Search-QA trajectory takes several hundred seconds. Generation is kept at about 1.4× the amount trained.

**Schedulers.** **FIFO** and **Random** ignore workloads. **Workload-fair FIFO / Random / LIFO** use the same between-workload quotas as our method and take the oldest, a random, or the freshest trajectory inside a workload. **Ours** is the full algorithm of the previous section ($$K = 8$$).
</div>

<div class="lang-zh" markdown="1">
**实验配置。** 每次 run 用 4 张 GPU：1 张给 trainer，3 张给 sampler。每个训练步用 16 个 prompt，每个 prompt 采 8 条 trajectory；staleness 超过 $$k = 256$$ 的 trajectory 会被淘汰。每个 setting 把几个 workload 按固定比例混在一起训练。为了模拟真实场景里工具调用和验证的耗时，我们给每一轮交互加了固定的延迟（Search-QA 200 秒，FrozenLake 100 秒，GSM8K 90 秒，Sokoban 30 秒，Countdown 和 WebShop 不加），所以 Countdown 几秒就能返回，Search-QA 要几百秒。生成量保持在训练量的约 1.4 倍。

**对比的 scheduler。** **FIFO** 和 **Random** 不区分 workload。**Workload-fair FIFO / Random / LIFO** 使用和我们的方法相同的 workload 配额，workload 内部分别取最旧的、随机取、取最新的。**Ours** 是上一节的完整算法（$$K = 8$$）。
</div>

| Setting | Model | Workload mix |
|---|---|---|
| 1 | Qwen3-0.6B | Search-QA 15% / FrozenLake 40% / Sokoban 15% / Countdown 30% |
| 2 | Qwen3-0.6B | Search-QA 15% / WebShop 40% / Sokoban (harder) 15% / Countdown 30% |
| 3 | Qwen3-0.6B | Search-QA 40% / WebShop 15% / Sokoban 30% / Countdown 15% |
| 4 | Qwen3-0.6B | GSM8K 40% / Search-QA 20% / Sokoban 20% / Countdown 20% (2,000 steps, $$k = 512$$) |
| 5 | Qwen3.5-2B | same as Setting 1 |
| 6 | Qwen3.5-2B | Search-QA 35% / FrozenLake 35% / Sokoban 20% / Countdown 10% |
| SWE | Qwen3.5-2B | Setting 1 workloads 80% / multi-turn SWE-smith 20% |

<div class="lang-en" markdown="1">
Each figure below starts with the **total** training curve of the mixed run (per-workload rewards weighted by the mix). Use the arrows or the tabs to see each workload. Curves show the average reward of the trajectories finished in every 50 training steps. All results are single runs; repeating a run moves the final total by 0.03–0.08.
</div>

<div class="lang-zh" markdown="1">
下面每张图的第一页是 mix run 的**总**训练曲线（各 workload 的 reward 按混合比例加权），点两边的箭头或下方的标签可以看每个 workload 各自的曲线。曲线画的是每 50 个训练步内完成的 trajectories 的平均 reward。所有结果都是单次 run；同一配置重复跑一次，最终总分可以相差 0.03 到 0.08。
</div>

### Setting 1: Base Mix

<div class="curve-carousel">
<div class="cc-track" tabindex="0">
<div class="cc-slide"><img src="/assets/img/blog/fairness-async-rl/curve-s1-0.svg" alt="Setting 1 (Qwen3-0.6B): training reward against training step, Total."></div>
<div class="cc-slide"><img src="/assets/img/blog/fairness-async-rl/curve-s1-1.svg" alt="Setting 1 (Qwen3-0.6B): training reward against training step, Search-QA."></div>
<div class="cc-slide"><img src="/assets/img/blog/fairness-async-rl/curve-s1-2.svg" alt="Setting 1 (Qwen3-0.6B): training reward against training step, FrozenLake."></div>
<div class="cc-slide"><img src="/assets/img/blog/fairness-async-rl/curve-s1-3.svg" alt="Setting 1 (Qwen3-0.6B): training reward against training step, Sokoban."></div>
<div class="cc-slide"><img src="/assets/img/blog/fairness-async-rl/curve-s1-4.svg" alt="Setting 1 (Qwen3-0.6B): training reward against training step, Countdown."></div>
</div>
<div class="cc-nav">
<button type="button" class="cc-arrow" data-dir="-1" aria-label="Previous">&#8249;</button>
<button type="button" class="cc-tab active" data-i="0">Total</button>
<button type="button" class="cc-tab" data-i="1">Search-QA</button>
<button type="button" class="cc-tab" data-i="2">FrozenLake</button>
<button type="button" class="cc-tab" data-i="3">Sokoban</button>
<button type="button" class="cc-tab" data-i="4">Countdown</button>
<button type="button" class="cc-arrow" data-dir="1" aria-label="Next">&#8250;</button>
</div>
<div class="cc-caption"><span class="lang-en"><strong>Figure 7.</strong> Setting 1 (Qwen3-0.6B): training reward of the mixed run, then each workload.</span><span class="lang-zh"><strong>图 7.</strong> Setting 1（Qwen3-0.6B）：mix run 的总训练曲线，往右是各个 workload。</span></div>
</div>

<div class="lang-en" markdown="1">
FIFO is clearly the slowest. The gap comes almost entirely from Countdown, the fastest-returning workload: under FIFO its fresh trajectories wait behind old ones. Our method ends highest.
</div>

<div class="lang-zh" markdown="1">
FIFO 明显最慢。差距几乎全部来自返回最快的 Countdown：在 FIFO 下，它的新 trajectory 要排在旧数据后面等。我们的方法最终最高。
</div>

### Setting 2: A Different Task Set

<div class="curve-carousel">
<div class="cc-track" tabindex="0">
<div class="cc-slide"><img src="/assets/img/blog/fairness-async-rl/curve-s2-0.svg" alt="Setting 2 (Qwen3-0.6B, WebShop instead of FrozenLake).: training reward against training step, Total."></div>
<div class="cc-slide"><img src="/assets/img/blog/fairness-async-rl/curve-s2-1.svg" alt="Setting 2 (Qwen3-0.6B, WebShop instead of FrozenLake).: training reward against training step, Search-QA."></div>
<div class="cc-slide"><img src="/assets/img/blog/fairness-async-rl/curve-s2-2.svg" alt="Setting 2 (Qwen3-0.6B, WebShop instead of FrozenLake).: training reward against training step, WebShop."></div>
<div class="cc-slide"><img src="/assets/img/blog/fairness-async-rl/curve-s2-3.svg" alt="Setting 2 (Qwen3-0.6B, WebShop instead of FrozenLake).: training reward against training step, Sokoban."></div>
<div class="cc-slide"><img src="/assets/img/blog/fairness-async-rl/curve-s2-4.svg" alt="Setting 2 (Qwen3-0.6B, WebShop instead of FrozenLake).: training reward against training step, Countdown."></div>
</div>
<div class="cc-nav">
<button type="button" class="cc-arrow" data-dir="-1" aria-label="Previous">&#8249;</button>
<button type="button" class="cc-tab active" data-i="0">Total</button>
<button type="button" class="cc-tab" data-i="1">Search-QA</button>
<button type="button" class="cc-tab" data-i="2">WebShop</button>
<button type="button" class="cc-tab" data-i="3">Sokoban</button>
<button type="button" class="cc-tab" data-i="4">Countdown</button>
<button type="button" class="cc-arrow" data-dir="1" aria-label="Next">&#8250;</button>
</div>
<div class="cc-caption"><span class="lang-en"><strong>Figure 8.</strong> Setting 2 (Qwen3-0.6B, WebShop instead of FrozenLake).</span><span class="lang-zh"><strong>图 8.</strong> Setting 2（Qwen3-0.6B，FrozenLake 换成 WebShop）。</span></div>
</div>

<div class="lang-en" markdown="1">
Workload-fair Random and Workload-fair LIFO have the highest totals here and our method is in the middle. But look at the Search-QA page: under Workload-fair LIFO it is never learned, and the total is carried by Countdown.
</div>

<div class="lang-zh" markdown="1">
这个 setting 里 Workload-fair Random 和 Workload-fair LIFO 的总分最高，我们的方法居中。但翻到 Search-QA 那一页可以看到：在 Workload-fair LIFO 下它始终没有学会，总分是靠 Countdown 撑起来的。
</div>

### Setting 3: Slow Workloads Dominate

<div class="curve-carousel">
<div class="cc-track" tabindex="0">
<div class="cc-slide"><img src="/assets/img/blog/fairness-async-rl/curve-s3-0.svg" alt="Setting 3 (Qwen3-0.6B, 70% of the mix is slow workloads).: training reward against training step, Total."></div>
<div class="cc-slide"><img src="/assets/img/blog/fairness-async-rl/curve-s3-1.svg" alt="Setting 3 (Qwen3-0.6B, 70% of the mix is slow workloads).: training reward against training step, Search-QA."></div>
<div class="cc-slide"><img src="/assets/img/blog/fairness-async-rl/curve-s3-2.svg" alt="Setting 3 (Qwen3-0.6B, 70% of the mix is slow workloads).: training reward against training step, WebShop."></div>
<div class="cc-slide"><img src="/assets/img/blog/fairness-async-rl/curve-s3-3.svg" alt="Setting 3 (Qwen3-0.6B, 70% of the mix is slow workloads).: training reward against training step, Sokoban."></div>
<div class="cc-slide"><img src="/assets/img/blog/fairness-async-rl/curve-s3-4.svg" alt="Setting 3 (Qwen3-0.6B, 70% of the mix is slow workloads).: training reward against training step, Countdown."></div>
</div>
<div class="cc-nav">
<button type="button" class="cc-arrow" data-dir="-1" aria-label="Previous">&#8249;</button>
<button type="button" class="cc-tab active" data-i="0">Total</button>
<button type="button" class="cc-tab" data-i="1">Search-QA</button>
<button type="button" class="cc-tab" data-i="2">WebShop</button>
<button type="button" class="cc-tab" data-i="3">Sokoban</button>
<button type="button" class="cc-tab" data-i="4">Countdown</button>
<button type="button" class="cc-arrow" data-dir="1" aria-label="Next">&#8250;</button>
</div>
<div class="cc-caption"><span class="lang-en"><strong>Figure 9.</strong> Setting 3 (Qwen3-0.6B, 70% of the mix is slow workloads).</span><span class="lang-zh"><strong>图 9.</strong> Setting 3（Qwen3-0.6B，慢任务占 70%）。</span></div>
</div>

<div class="lang-en" markdown="1">
When slow workloads make up most of the mix, the schedulers end close together. Our method is ahead at mid-run, and the differences at the end are within run-to-run noise.
</div>

<div class="lang-zh" markdown="1">
慢任务占多数时，各 scheduler 最终比较接近。我们的方法在训练中段领先，最后的差距在单次 run 的波动之内。
</div>

### Setting 4: With GSM8K, Longer Training

<div class="curve-carousel">
<div class="cc-track" tabindex="0">
<div class="cc-slide"><img src="/assets/img/blog/fairness-async-rl/curve-s4-0.svg" alt="Setting 4 (Qwen3-0.6B, 2,000 steps).: training reward against training step, Total."></div>
<div class="cc-slide"><img src="/assets/img/blog/fairness-async-rl/curve-s4-1.svg" alt="Setting 4 (Qwen3-0.6B, 2,000 steps).: training reward against training step, GSM8K."></div>
<div class="cc-slide"><img src="/assets/img/blog/fairness-async-rl/curve-s4-2.svg" alt="Setting 4 (Qwen3-0.6B, 2,000 steps).: training reward against training step, Search-QA."></div>
<div class="cc-slide"><img src="/assets/img/blog/fairness-async-rl/curve-s4-3.svg" alt="Setting 4 (Qwen3-0.6B, 2,000 steps).: training reward against training step, Sokoban."></div>
<div class="cc-slide"><img src="/assets/img/blog/fairness-async-rl/curve-s4-4.svg" alt="Setting 4 (Qwen3-0.6B, 2,000 steps).: training reward against training step, Countdown."></div>
</div>
<div class="cc-nav">
<button type="button" class="cc-arrow" data-dir="-1" aria-label="Previous">&#8249;</button>
<button type="button" class="cc-tab active" data-i="0">Total</button>
<button type="button" class="cc-tab" data-i="1">GSM8K</button>
<button type="button" class="cc-tab" data-i="2">Search-QA</button>
<button type="button" class="cc-tab" data-i="3">Sokoban</button>
<button type="button" class="cc-tab" data-i="4">Countdown</button>
<button type="button" class="cc-arrow" data-dir="1" aria-label="Next">&#8250;</button>
</div>
<div class="cc-caption"><span class="lang-en"><strong>Figure 10.</strong> Setting 4 (Qwen3-0.6B, 2,000 steps).</span><span class="lang-zh"><strong>图 10.</strong> Setting 4（Qwen3-0.6B，训练 2,000 步）。</span></div>
</div>

<div class="lang-en" markdown="1">
Our method learns faster in the first half, most visibly on Search-QA and Sokoban; by step 2,000 the other schedulers have partly caught up.
</div>

<div class="lang-zh" markdown="1">
我们的方法在前半程学得更快，在 Search-QA 和 Sokoban 上最明显；到第 2,000 步时其他 scheduler 追回了一部分。
</div>

### Setting 5: A Larger Model

<div class="curve-carousel">
<div class="cc-track" tabindex="0">
<div class="cc-slide"><img src="/assets/img/blog/fairness-async-rl/curve-s5-0.svg" alt="Setting 5 (Qwen3.5-2B, same mix as Setting 1).: training reward against training step, Total."></div>
<div class="cc-slide"><img src="/assets/img/blog/fairness-async-rl/curve-s5-1.svg" alt="Setting 5 (Qwen3.5-2B, same mix as Setting 1).: training reward against training step, Search-QA."></div>
<div class="cc-slide"><img src="/assets/img/blog/fairness-async-rl/curve-s5-2.svg" alt="Setting 5 (Qwen3.5-2B, same mix as Setting 1).: training reward against training step, FrozenLake."></div>
<div class="cc-slide"><img src="/assets/img/blog/fairness-async-rl/curve-s5-3.svg" alt="Setting 5 (Qwen3.5-2B, same mix as Setting 1).: training reward against training step, Sokoban."></div>
<div class="cc-slide"><img src="/assets/img/blog/fairness-async-rl/curve-s5-4.svg" alt="Setting 5 (Qwen3.5-2B, same mix as Setting 1).: training reward against training step, Countdown."></div>
</div>
<div class="cc-nav">
<button type="button" class="cc-arrow" data-dir="-1" aria-label="Previous">&#8249;</button>
<button type="button" class="cc-tab active" data-i="0">Total</button>
<button type="button" class="cc-tab" data-i="1">Search-QA</button>
<button type="button" class="cc-tab" data-i="2">FrozenLake</button>
<button type="button" class="cc-tab" data-i="3">Sokoban</button>
<button type="button" class="cc-tab" data-i="4">Countdown</button>
<button type="button" class="cc-arrow" data-dir="1" aria-label="Next">&#8250;</button>
</div>
<div class="cc-caption"><span class="lang-en"><strong>Figure 11.</strong> Setting 5 (Qwen3.5-2B, same mix as Setting 1).</span><span class="lang-zh"><strong>图 11.</strong> Setting 5（Qwen3.5-2B，混合比例与 Setting 1 相同）。</span></div>
</div>

<div class="lang-en" markdown="1">
With a larger model the picture is the same as in Setting 1: FIFO is last, and our method and Workload-fair LIFO are on top, with the largest gains on Sokoban and Countdown.
</div>

<div class="lang-zh" markdown="1">
换成更大的模型后，结论和 Setting 1 一样：FIFO 最低，我们的方法和 Workload-fair LIFO 最高，提升最大的是 Sokoban 和 Countdown。
</div>

### Setting 6: Larger Model, Slow Workloads Dominate

<div class="curve-carousel">
<div class="cc-track" tabindex="0">
<div class="cc-slide"><img src="/assets/img/blog/fairness-async-rl/curve-s6-0.svg" alt="Setting 6 (Qwen3.5-2B, 70% of the mix is slow workloads).: training reward against training step, Total."></div>
<div class="cc-slide"><img src="/assets/img/blog/fairness-async-rl/curve-s6-1.svg" alt="Setting 6 (Qwen3.5-2B, 70% of the mix is slow workloads).: training reward against training step, Search-QA."></div>
<div class="cc-slide"><img src="/assets/img/blog/fairness-async-rl/curve-s6-2.svg" alt="Setting 6 (Qwen3.5-2B, 70% of the mix is slow workloads).: training reward against training step, FrozenLake."></div>
<div class="cc-slide"><img src="/assets/img/blog/fairness-async-rl/curve-s6-3.svg" alt="Setting 6 (Qwen3.5-2B, 70% of the mix is slow workloads).: training reward against training step, Sokoban."></div>
<div class="cc-slide"><img src="/assets/img/blog/fairness-async-rl/curve-s6-4.svg" alt="Setting 6 (Qwen3.5-2B, 70% of the mix is slow workloads).: training reward against training step, Countdown."></div>
</div>
<div class="cc-nav">
<button type="button" class="cc-arrow" data-dir="-1" aria-label="Previous">&#8249;</button>
<button type="button" class="cc-tab active" data-i="0">Total</button>
<button type="button" class="cc-tab" data-i="1">Search-QA</button>
<button type="button" class="cc-tab" data-i="2">FrozenLake</button>
<button type="button" class="cc-tab" data-i="3">Sokoban</button>
<button type="button" class="cc-tab" data-i="4">Countdown</button>
<button type="button" class="cc-arrow" data-dir="1" aria-label="Next">&#8250;</button>
</div>
<div class="cc-caption"><span class="lang-en"><strong>Figure 12.</strong> Setting 6 (Qwen3.5-2B, 70% of the mix is slow workloads).</span><span class="lang-zh"><strong>图 12.</strong> Setting 6（Qwen3.5-2B，慢任务占 70%）。</span></div>
</div>

<div class="lang-en" markdown="1">
All workload-aware schedulers that avoid the oldest data beat FIFO. Workload-fair Random ends slightly above our method here.
</div>

<div class="lang-zh" markdown="1">
所有区分 workload、并且不先取最旧数据的 scheduler 都高于 FIFO。这个 setting 里 Workload-fair Random 最终略高于我们的方法。
</div>

### Adding Multi-turn SWE

<div class="curve-carousel">
<div class="cc-track" tabindex="0">
<div class="cc-slide"><img src="/assets/img/blog/fairness-async-rl/curve-swe-0.svg" alt="Setting 1 workloads plus multi-turn SWE-smith at 20% of the mix (Qwen3.5-2B). FIFO against two runs of our method.: training reward against training step, Total."></div>
<div class="cc-slide"><img src="/assets/img/blog/fairness-async-rl/curve-swe-1.svg" alt="Setting 1 workloads plus multi-turn SWE-smith at 20% of the mix (Qwen3.5-2B). FIFO against two runs of our method.: training reward against training step, Search-QA."></div>
<div class="cc-slide"><img src="/assets/img/blog/fairness-async-rl/curve-swe-2.svg" alt="Setting 1 workloads plus multi-turn SWE-smith at 20% of the mix (Qwen3.5-2B). FIFO against two runs of our method.: training reward against training step, FrozenLake."></div>
<div class="cc-slide"><img src="/assets/img/blog/fairness-async-rl/curve-swe-3.svg" alt="Setting 1 workloads plus multi-turn SWE-smith at 20% of the mix (Qwen3.5-2B). FIFO against two runs of our method.: training reward against training step, Sokoban."></div>
<div class="cc-slide"><img src="/assets/img/blog/fairness-async-rl/curve-swe-4.svg" alt="Setting 1 workloads plus multi-turn SWE-smith at 20% of the mix (Qwen3.5-2B). FIFO against two runs of our method.: training reward against training step, Countdown."></div>
<div class="cc-slide"><img src="/assets/img/blog/fairness-async-rl/curve-swe-5.svg" alt="Setting 1 workloads plus multi-turn SWE-smith at 20% of the mix (Qwen3.5-2B). FIFO against two runs of our method.: training reward against training step, SWE."></div>
</div>
<div class="cc-nav">
<button type="button" class="cc-arrow" data-dir="-1" aria-label="Previous">&#8249;</button>
<button type="button" class="cc-tab active" data-i="0">Total</button>
<button type="button" class="cc-tab" data-i="1">Search-QA</button>
<button type="button" class="cc-tab" data-i="2">FrozenLake</button>
<button type="button" class="cc-tab" data-i="3">Sokoban</button>
<button type="button" class="cc-tab" data-i="4">Countdown</button>
<button type="button" class="cc-tab" data-i="5">SWE</button>
<button type="button" class="cc-arrow" data-dir="1" aria-label="Next">&#8250;</button>
</div>
<div class="cc-caption"><span class="lang-en"><strong>Figure 13.</strong> Setting 1 workloads plus multi-turn SWE-smith at 20% of the mix (Qwen3.5-2B). FIFO against two runs of our method.</span><span class="lang-zh"><strong>图 13.</strong> Setting 1 的四个 workload 加上占 20% 的多轮 SWE-smith（Qwen3.5-2B）。FIFO 对比我们方法的两次 run。</span></div>
</div>

<div class="lang-en" markdown="1">
With long multi-turn SWE episodes in the mix, our total is clearly above FIFO. The lead comes from FrozenLake, Sokoban and Countdown; on SWE itself the two schedulers are level.
</div>

<div class="lang-zh" markdown="1">
混入很长的多轮 SWE 任务后，我们的总分明显高于 FIFO。领先来自 FrozenLake、Sokoban 和 Countdown；SWE 单项上两者持平。
</div>

### Final Scores

<div class="lang-en" markdown="1">
Validation scores on held-out prompts at the same number of training steps (1,000; 2,000 in Setting 4), weighted by the mix:
</div>

<div class="lang-zh" markdown="1">
同样训练步数下（1,000 步，Setting 4 是 2,000 步）held-out prompts 上的验证分数，按混合比例加权：
</div>

| Setting | FIFO | Random | Workload-fair FIFO | Workload-fair Random | Workload-fair LIFO | Ours |
|---|---|---|---|---|---|---|
| 1 | 0.198 | 0.278 | 0.305 | 0.291 | 0.300 | **0.367** |
| 2 | 0.357 | 0.423 | 0.366 | **0.439** | 0.432 | 0.400 |
| 3 | 0.345 | 0.298 | 0.333 | **0.353** | 0.323 | 0.347 |
| 4 | 0.553 | 0.538 | 0.491 | 0.540 | 0.556 | **0.574** |
| 5 | 0.567 | 0.596 | 0.517 | 0.602 | 0.642 | **0.657** |
| 6 | 0.517 | 0.493 | 0.503 | **0.635** | 0.572 | 0.593 |
| Mean | 0.423 | 0.438 | 0.419 | 0.477 | 0.471 | **0.490** |
| SWE (20%) | 0.525 | — | — | — | — | **0.657 / 0.678** |

<div class="lang-en" markdown="1">
- **FIFO pays a clear price** in a multi-workload mix; our method is never below it.
- **Most of the gain comes from fairness between workloads**, combined with not training on the oldest data. Quotas with oldest-first inside a workload (Workload-fair FIFO) do not help.
- **Our method has the best mean** and is first or second in five of six settings. Its margin over Workload-fair Random is small; what it adds is freshness. In Setting 5 it trains on data about 36–65 versions old, like Workload-fair LIFO (33–65) and against 114–130 for Workload-fair Random, while slow trajectories are trained at 74% of their arrival share (55% for Workload-fair LIFO).
- Removing any single part of the method (clusters, eviction, quota slack, soft LIFO) changes the score by no more than run-to-run noise.

*Results with a larger model (Qwen3.5-4B) and cluster visualizations will be added.*
</div>

<div class="lang-zh" markdown="1">
- **FIFO 在多 workload 混合训练里明显吃亏**；我们的方法在所有 setting 里都不低于它。
- **大部分收益来自 workload 之间的 fairness**，加上不去训练最旧的数据。只加配额、workload 内部仍然先取最旧的（Workload-fair FIFO）没有帮助。
- **我们的方法平均分最高**，在六个 setting 中的五个排第一或第二。它相对 Workload-fair Random 的优势不大，多出来的是数据新鲜度：在 Setting 5 里，它训练到的数据大约旧 36 到 65 个版本，和 Workload-fair LIFO（33 到 65）相当，而 Workload-fair Random 是 114 到 130；同时慢 trajectory 被训练的比例是到达比例的 74%（Workload-fair LIFO 是 55%）。
- 去掉方法的任何一个部分（聚类、淘汰、配额浮动、Soft LIFO），分数的变化都不超过单次 run 的波动。

*更大模型（Qwen3.5-4B）的结果和聚类可视化将在之后补充。*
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

<script>
  (function () {
    var root = document.getElementById("markdown-content") || document.body;
    var buttons = document.querySelectorAll(".lang-btn[data-set-lang]");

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
    }

    var params = new URLSearchParams(window.location.search);
    var urlLang = params.get("lang");
    var savedLang = null;
    try { savedLang = localStorage.getItem("fairness-async-rl-lang"); } catch (e) {}
    setLang(urlLang || savedLang || "en", false);

    document.querySelectorAll(".curve-carousel").forEach(function (car) {
      var track = car.querySelector(".cc-track");
      var tabs = car.querySelectorAll(".cc-tab");
      function cur() { return Math.round(track.scrollLeft / Math.max(track.clientWidth, 1)); }
      function go(i) {
        i = Math.max(0, Math.min(tabs.length - 1, i));
        track.scrollTo({ left: i * track.clientWidth, behavior: "smooth" });
      }
      function mark() {
        var c = cur();
        tabs.forEach(function (t, i) { t.classList.toggle("active", i === c); });
      }
      tabs.forEach(function (t, i) { t.addEventListener("click", function () { go(i); }); });
      car.querySelectorAll(".cc-arrow").forEach(function (a) {
        a.addEventListener("click", function () { go(cur() + Number(a.getAttribute("data-dir"))); });
      });
      track.addEventListener("scroll", mark);
      track.addEventListener("keydown", function (e) {
        if (e.key === "ArrowRight") { e.preventDefault(); go(cur() + 1); }
        if (e.key === "ArrowLeft") { e.preventDefault(); go(cur() - 1); }
      });
    });

    buttons.forEach(function (btn) {
      btn.addEventListener("click", function () {
        setLang(btn.getAttribute("data-set-lang"), true);
      });
    });
  })();
</script>
