---
title: 学术笔记示例：公式与引用
publish: true
date: 2026-12-23
tags:
  - example
  - research
description: 演示 Quartz 5 中的 KaTeX 数学公式、Callout 定理块与 BibTeX 参考文献引用。
---

这是一个公开的学术写作示例。

## 数学公式（KaTeX）

行内公式：$\hat{\theta}_n \xrightarrow{p} \theta^*$。

独立公式：

$$
R_T = \sum_{t=1}^T \bigl( \mu^* - \mu_{A_t} \bigr) \le O\!\left(\sqrt{K T \log T}\right).
$$

## 定理与证明块

> [!info] Lemma 1 (Hoeffding's Inequality)
> 设 $X_1, \dots, X_n$ 独立且 $X_i \in [a_i, b_i]$，则对任意 $\varepsilon > 0$，有
> $$
> \mathbb{P}\!\left(\sum_{i=1}^n (X_i - \mathbb{E}[X_i]) \ge \varepsilon\right) \le \exp\!\left(-\frac{2\varepsilon^2}{\sum_{i=1}^n (b_i - a_i)^2}\right).
> $$

## 文献引用（BibTeX）

通过 `content/bibliography.bib` 可以直接使用 Pandoc/BibTeX 风格引用，例如 [@lattimore2020bandit]。

## 未公开草稿隔离演示

注意：这里**不要**链接私有笔记；`content/ideas/example-private-idea.md` 没有 `publish: true`，在构建时会被自动过滤。
