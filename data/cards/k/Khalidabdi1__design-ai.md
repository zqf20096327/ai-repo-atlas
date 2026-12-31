# Khalidabdi1/design-ai

⭐ 257 · MIT · 推送 2026-12-30 · [GitHub](https://github.com/Khalidabdi1/design-ai) · 个人维护

**为 AI 编码代理提供的网站 DESIGN.md 设计系统文件库**

从公开网站提取的 DESIGN.md 文件集合，覆盖 Apple、Stripe、Figma 等多个品牌，按社交、电商、金融、AI 等类别组织。每份文件遵循 9 段固定结构（视觉主题、色彩语义、排版、组件、布局、阴影层级、约束、响应式、Agent 提示词），供 AI 代理读取后生成与目标设计系统一致的 UI。使用方式为复制文件到项目根目录并在提示词中指定其为设计依据；仓库附 llms.txt 供机器解析，采用 MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每份 DESIGN.md 遵循统一的 9 段结构并附 Agent Prompt Guide
- 按品牌类别组织的可检索设计系统文件库
- 包含 llms.txt 机器可读摘要
- MIT 许可

## 适用场景

- 用 AI 编码代理生成贴近特定品牌设计语言的前端
- 设计师做提示词驱动的 UI 生成实验
- 研究结构化的公开设计系统参考

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L5: This repository is a curated library of `DESIGN.md` files extracted from real public websites so AI agents can gener
> L59: Every file follows a consistent 9-section format:
> L465: - developers using AI coding agents to generate frontends

## 星数曲线

```mermaid
xychart-beta
    title "Khalidabdi1/design-ai 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-05", "2026-12-22", "2026-12-31"]
    y-axis "stars" 253 --> 258
    line [254, 255, 257, 257]
```

2026-12-02 254 → 2026-12-31 257（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `7687c0be933b` · [字段定义](../../DATASET.md)*
