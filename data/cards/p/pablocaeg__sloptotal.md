# pablocaeg/sloptotal

⭐ 248 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/pablocaeg/sloptotal) · [官网](https://sloptotal.com) · 个人维护

**自托管 AI 生成文本检测器：23 个引擎并行打分出校准结果**

自托管 Web 服务与 API：粘贴文本、上传 PDF/Word 或给 URL，23 个独立检测引擎（DeBERTa/RoBERTa 分类器、Binoculars、Fast-DetectGPT、GLTR、困惑度与启发式）并行打分，校准集成输出 0-100 分与逐引擎结果，并附逐段热图。所有精度数字基于公开 SlopBench 基准（1,626 人类文本+1,626 AI 文本）。本地运行数据不出机器，无需 GPU、账号或 API key；约 80 词以下为弱信号，非母语写作者误报率较高。面向需要私有化 AI 内容检测的个人与团队。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 23 个引擎并行检测，逐引擎结果可查，校准集成输出单一分数
- SlopBench 公开基准实测精度（AUC 0.942，附语料与原始逐样本分数）
- 支持文本、URL 与 .pdf/.docx/.txt/.md 上传，提供逐段热图 API
- 提供 MCP server（analyze_text 等 3 个工具）与 Python/Node/Go/Ruby 客户端示例

## 适用场景

- 在本地或自有服务器上检测文本是否为 AI 生成，不把内容发给第三方
- 检查某个网页是否由 Lovable、v0、Bolt 等 AI 应用构建器生成
- 通过 API 批量扫描短句或 URL 列表，对内容做逐段热图分析
- 作为 MCP 工具接入 Claude Code、Cursor 等客户端供 agent 调用

## 场景标签

 · 领域:内容安全/AI 生成内容检测

## 证据(README 行号)

> L17: give it a URL. Twenty-three independent AI detectors (neural classifiers,
> L20: engine. It runs on your own CPU, so nothing you scan leaves your machine.
> L22: It is a free, self-hosted, open-source alternative to hosted AI content

## 星数曲线

```mermaid
xychart-beta
    title "pablocaeg/sloptotal 星数(近 26 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 113 --> 260
    line [125, 127, 129, 132, 133, 134, 138, 144, 148, 150, 154, 155, 160, 167, 170, 176, 182, 190, 202, 211, 215, 223, 226, 236, 244, 248]
```

2026-11-18 125 → 2026-12-17 248（+123）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `660b69fd9919` · [字段定义](../../DATASET.md)*
