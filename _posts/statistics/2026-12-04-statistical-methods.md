---
title: "临床试验统计方法精选｜2026-12-04"
date: "2026-12-04 09:57:26 +0800"
section: statistics
format: research_digest
permalink: /statistics/2026-12-04/
week: "2026-11-27 至 2026-12-04"
summary: "关注多因素平台试验的贝叶斯动态借用，以及 FDA 正式发布 E6(R3) Annex 2 对创新试验设计的意义。"
topics: ["bayesian", "other"]
tags: ["Bayesian borrowing", "platform trial", "ICH E6(R3)", "quality by design"]
---

## 本周判断

检索窗口：2026-11-27 09:57 至 2026-12-04 09:57（北京时间）。本期优先关注一篇平台设计预印本和一项美国监管更新。预印本仅提供日期，无法核实精确发布时间，按日期纳入窗口起始日。检索覆盖公开索引及监管网站，并非系统综述。

本次未核实到值得单独推荐的新增 estimand/E9(R1)、missing data、经典组序贯边界或 SSR 论文。ICH E20 官方页面仍列为 2025 年 6 月 25 日 Step 2b 草案，不作为新增指南。

## 方法精选

### 1. Bayesian Hierarchical Adaptive Random Partition (BHARP) Model for Factorial Adaptive Platform Trials

**发布日期 / 来源类型 / 阅读范围：** 2026-11-27；Zhao 与 Golchi，arXiv 预印本；核对公开摘要、引言和模型部分，未完整核验全部模拟表格。

**核心新意。** 将已有 BHARP 模型用于多因素平台试验，避免预先固定所有治疗组合与患者分层之间的信息共享关系。

**主要统计方法。** 采用有限混合层级模型对组合与分层单元的均值进行聚类，利用可逆跳跃 MCMC 对不同分组结构进行后验平均，并结合后验概率驱动的干预淘汰和反应适应性随机化。摘要报告，在同质及非加性情景中，较预设借用结构通常减少估计误差与错误淘汰。

**适用场景与局限。** 适合多药联合、多亚组的探索性平台研究。公开模型采用正态结局及共同组内精度；推广到生存或二分类终点需另行验证。模拟结果不能直接证明确证性试验的强一类错误控制。

**为何值得读。** 借用模型的错误设定可能同时影响效应估计和后续治疗选择，而不仅仅影响估计精度。

**对研发/设计的启示。** 建议将不借用、固定借用和动态借用纳入同一模拟比较，重点检查稀有亚组、交互作用、错误淘汰、估计偏倚及最终选择率。对于确证性应用，另外验证多重性和整体错误率。

**来源：** [arXiv 公开正文](https://arxiv.org/html/2611.36790v1)

### 2. FDA 发布 E6(R3) Good Clinical Practice: Annex 2 最终指南

**发布日期 / 来源类型 / 阅读范围：** 2026-12-03（美国官方发布日期）；FDA 最终行业指南；核对官方发布页面、联邦公报公告及 ICH 状态页，未逐条阅读全文。

**核心新意。** 本周新增的是 FDA 正式发布，而非 ICH 首次通过；ICH 已于 2026-06-03 通过 Annex 2。美国发布将其与既有原则和 Annex 1 合并，进一步明确去中心化、实用性试验和真实世界数据应用的质量管理。

**主要统计方法。** 该文件不是新的统计检验指南。其方法学关联在于数据适用性、关键质量因素和研究设计的一致性。以下为研发层面的推论：若常规诊疗数据承担主要终点，应事先评价测量频率、数据完整性、组间可比性及失访机制，并验证这些因素对效应估计的影响。

**适用场景与局限。** 适合引入远程评估、常规诊疗流程或真实世界数据的研究。正式 GCP 指南并不自动认可外部对照的因果识别假设，也不替代 E9(R1) 或具体适应性设计的统计论证。

**为何值得读。** 创新设计能否生成可信证据，不仅取决于模型，也取决于数据生成过程是否支持目标临床问题。

**对研发/设计的启示。** 在选择传统随机试验、实用性试验或混合数据来源设计时，应同时评估运营效率与证据可靠性，而非仅比较成本和入组速度。对关键终点开展数据来源验证及缺失机制情景分析。

**来源：** [FDA 最终指南页面](https://www.fda.gov/regulatory-information/search-fda-guidance-documents/e6r3-good-clinical-practice-annex-2)；[FDA 新增指南清单](https://www.fda.gov/drugs/guidances-drugs/newly-added-guidance-documents-drugs)；[联邦公报公告](https://public-inspection.federalregister.gov/2026-24478.pdf)；[ICH E6 官方页面](https://ich.org/guidelines/e6/)

## 对研发 / 设计的启示

- 多队列、多组合研究中，信息借用的价值应与错误研发决策的代价一起评价。
- 创新试验的数据采集方式应与估计目标共同设计；运营便利不能替代证据质量。
- 继续跟踪 E20 正式版本：[ICH E20 状态](https://ich.org/guidelines-under-development/e20/)；[FDA 草案](https://www.fda.gov/regulatory-information/search-fda-guidance-documents/e20-adaptive-designs-clinical-trials)。
