---
title: SafeAlign — 大语言模型安全对齐工具包
summary: 一套全面的大语言模型对齐工具包，支持 RLHF、DPO 和宪法式 AI 等方法。
tags:
  - AI 安全
  - 大语言模型
  - 开源
date: "2025-08-20"

image:
  caption: "SafeAlign 训练流程"
  focal_point: "Top"

links:
  - icon: github
    icon_pack: fab
    name: 代码
    url: https://github.com/weizhang-ai/safealign
  - icon: file-pdf
    icon_pack: fas
    name: 论文
    url: https://arxiv.org/abs/example
---

## 🛡️ SafeAlign

一套端到端的工具包，用于将大语言模型与人类价值观和安全要求对齐。SafeAlign 为所有主流对齐方法提供了统一接口。

### 支持的方法

- **RLHF**（基于人类反馈的强化学习）— 基于 PPO 算法，支持自定义奖励模型
- **DPO**（直接偏好优化）— 无需参考模型，训练稳定高效
- **宪法式 AI** — 基于规则的自我批评与修正
- **SafeAlign-RL** — 我们提出的新方法，结合 KL 约束强化学习与安全评估器

### 功能特点

- 🔌 **即插即用**：兼容所有 HuggingFace 格式的模型
- 📊 **内置评测**：毒性、诚实度和偏见基准测试
- 🎛️ **精细控制**：可按应用场景调整安全-效用权衡
- 📈 **可扩展**：已在 1B 至 70B 参数模型上测试验证
- 🧪 **红队测试套件**：包含 1 万+ 提示词的自动化对抗测试
