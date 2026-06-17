---
title: "语言模型是少样本多语言学习者"
authors:
  - 张伟
  - 陈逸鸿
  - Graham Neubig
date: "2023-07-09"
doi: "10.18653/v1/2023.acl-long.123"

publication: "*第 61 届国际计算语言学协会年会 (ACL) 论文集*"
publication_short: "ACL 2023"
publication_types: ["1"]

abstract: |
  本文系统性地证明了大规模语言模型在未经显式多语言训练的情况下，
  展现出强大的少样本多语言能力。通过覆盖 50 余种语言的大规模实验，
  我们发现模型参数规模的扩大和指令微调会促发涌现式的跨语言迁移能力。
  我们提出了新的评测基准 **X-FewShot**，涵盖 24 种类型学多样化的语言
  和 8 个 NLP 任务。实验结果表明，超过 100 亿参数的模型可以在多语言
  任务上媲美专用的多语言模型，挑战了"语言特定工程是多语言 NLP 的
  必要条件"这一传统认知。

featured: true
image:
  caption: "不同模型规模的跨语言迁移表现"
  focal_point: "Smart"

links:
  - name: PDF
    url: https://aclanthology.org/2023.acl-long.123.pdf
  - name: 代码
    url: https://github.com/weizhang-ai/x-fewshot
  - name: 幻灯片
    url: https://slides.example.com
  - name: BibTeX
    url: https://aclanthology.org/2023.acl-long.123.bib

tags:
  - 大语言模型
  - 多语言 NLP
  - 少样本学习
---

## 摘要

本文荣获 **ACL 2023 最佳论文奖**。我们发现大语言模型通过规模扩展能够自然习得多语言能力，挑战了"必须针对每种语言独立开发模型"的传统范式。
