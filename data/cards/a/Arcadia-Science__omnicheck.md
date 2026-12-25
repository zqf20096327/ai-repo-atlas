# Arcadia-Science/omnicheck

⭐ 4 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/Arcadia-Science/omnicheck) · [官网](https://doi.org/10.57844/arcadia-7umu-tftu) · 组织维护

**为科研人员检查论文、协议、代码与数据的严谨性工具集**

面向科研作者的本地 AI 工具集：OmniReport 从严谨性、方法、协议、数据、代码、风格六方面检查论文并汇总为一份报告，另附演示文稿转初稿、补充材料归类、受众评分、同行反馈人查找、社交帖起草等工具。使用方式有三：直接复制 chat/ 目录中的提示词、向 Claude/ChatGPT/Gemini 上传技能、或通过 uv 在本地运行应用；本地应用需自备 OpenAI 和/或 Anthropic API key，费用由用户直接向提供商支付。README 声明其为 demo 而非受支持产品，且仅在 macOS 上测试过。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OmniReport 六类检查（严谨性/方法/协议/数据/代码/风格）合并为一份报告
- 三种使用方式：复制提示词、上传技能到 Claude/ChatGPT/Gemini、本地运行应用
- 本地语音转录可选安装（faster-whisper 模型，数据不上传）
- 运行前显示成本估算，可按低/中/高成本档选模型并设停止阈值

## 适用场景

- 投稿前检查论文的方法学严谨性与可复现性问题
- 审查配套协议、数据存档与代码仓库的完整性
- 把演示文稿转录整理成论文初稿
- 为论文查找可能提供反馈的研究者并起草推广帖

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L3: AI tools to help you write, check, and share scientific papers. We call them pubs. This app is an experimental compa
> L7: |OmniReport|Reviews your paper and its protocols, data, and code for rigor and reproducibility issues, then combines
> L18: - **Run the app on your computer:** see below. You'll need a paid OpenAI and/or Anthropic API key.

## 星数曲线

```mermaid
xychart-beta
    title "Arcadia-Science/omnicheck 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-25"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-21 4 → 2026-12-25 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `ef5d06959b8b` · [字段定义](../../DATASET.md)*
