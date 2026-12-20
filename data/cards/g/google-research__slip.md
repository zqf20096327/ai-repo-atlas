# google-research/slip

⭐ 20 · Python · 推送 2026-10-29 · [GitHub](https://github.com/google-research/slip) · 组织维护

**面向科研的蛋白质序列合成适应度工程沙盒环境**

SLIP（Synthetic Landscape Inference for Proteins）是一个用合成适应度函数对蛋白质序列进行工程改造的沙盒环境，来自 Google Research 的研究代码。用户通过 landscape（适应度景观）对象评估与改造序列；安装要求 Python >= 3.7，建议使用 virtualenv 隔离依赖，通过 pip 安装 requirements.txt，附带单元测试与 Colab 示例。README 注明项目并非官方支持的 Google 产品。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 提供蛋白质序列合成适应度函数沙盒环境
- landscape 构建基于 Mogwai 训练 Potts 模型，仅需 .a3m 格式比对（真实接触图可选）
- 提供 Colab 示例与单元测试脚本

## 适用场景

- 用合成适应度函数评估和改造蛋白质序列
- 基于 .a3m 比对构建新的 protein landscape
- 复现论文中的蛋白质设计实验

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L3: # SLIP - Synthetic Landscape Inference for Proteins
> L5: SLIP is a sandbox environment for engineering protein sequences with

## 星数曲线

```mermaid
xychart-beta
    title "google-research/slip 星数(近 2 点)"
    x-axis ["2026-12-13", "2026-12-20"]
    y-axis "stars" 19 --> 21
    line [20, 20]
```

2026-12-13 20 → 2026-12-20 20（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 mid · 依据 README sha `c1c71e25869c` · [字段定义](../../DATASET.md)*
