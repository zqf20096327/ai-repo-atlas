# pablocaeg/sloptotal

⭐ 190 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/pablocaeg/sloptotal) · [官网](https://sloptotal.com) · 个人维护

**自托管的 AI 生成文本检测器：23 个引擎给出一个校准分**

自托管的 AI 生成文本检测服务：粘贴文本、提交 PDF/Word/URL，23 个独立检测引擎（神经网络分类器、统计检验、语言学启发式）并行打分，校准集成输出 0-100 总分与逐引擎结果。运行在本地 CPU，文本不出本机；附带 MCP 工具接入 Claude Code/Cursor 等 agent，以及检测 Lovable、v0、Bolt 等 AI 应用构建器网站指纹的 site check。要求约 12 GB 内存与 9 GB 磁盘，无需 GPU、账号或 API key。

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

- 23 个检测引擎并行打分，输出校准总分与逐引擎投票
- 在 SlopBench 公开基准上实测并公布准确率与失败案例（含非母语误报、humanizer 绕过）
- 支持文本、URL 与 .pdf/.docx/.txt/.md 文档，含逐段落热图 API
- MCP 工具可被 Claude Code、Cursor、VS Code、Claude Desktop 调用

## 适用场景

- 检查一段文本或网页内容是否为 AI 生成
- 检测某个网站是否由 AI 应用构建器（如 Lovable/v0）生成
- 自托管环境下对批量文本片段做隐私合规的 AI 检测

## 场景标签

 · 领域:内容检测/AI 安全

## 证据(README 行号)

> L16: **VirusTotal for AI-generated text.** Paste text, drop in a PDF or Word file, or
> L22: It is a free, self-hosted, open-source alternative to hosted AI content
> L61: **Requirements.** About 12 GB of RAM (the loaded models take about 8.3 GB, an

## 星数曲线

```mermaid
xychart-beta
    title "pablocaeg/sloptotal 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 95 --> 198
    line [103, 108, 112, 113, 114, 115, 119, 121, 125, 127, 129, 132, 133, 134, 138, 144, 148, 150, 154, 155, 160, 167, 170, 176, 182, 190, 190]
```

2026-11-08 103 → 2026-12-08 190（+87）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `6a8546bd5b52` · [字段定义](../../DATASET.md)*
