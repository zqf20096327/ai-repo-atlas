# pablocaeg/sloptotal

⭐ 309 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/pablocaeg/sloptotal) · [官网](https://sloptotal.com) · 个人维护 · 中文 README

**自托管 AI 文本检测器：23 个引擎并行检测并给出校准总分**

自托管的开源 AI 生成文本检测服务：粘贴文本、上传 PDF/Word 或给出 URL，23 个独立检测引擎（神经分类器、统计检验、语言学启发式）并行打分，校准集成输出 0-100 总分与逐引擎结果。所有检测在本机 CPU 上运行，文本不出机器；另提供站点检查识别 Lovable/v0 等 AI 应用构建器指纹，以及 MCP server 供 agent 调用。准确率在自建的 SlopBench 基准上测量并公开数据。要求约 12 GB 内存与 10 GB 磁盘。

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

- 23 个检测引擎并行打分，校准集成输出单一分数与逐引擎报告
- 文本、URL、PDF/DOCX 上传均可检测，支持逐段落热力图
- Docker 一条命令自托管，CPU 即可运行，无需 GPU/API key
- MCP server 集成 Claude Code/Cursor/VS Code，提供 Python/Node/Go/Ruby 示例客户端

## 适用场景

- 自托管检测文本是否由 AI 生成，且不出本机
- 检查某网站是否由 AI 应用构建器生成
- 为 agent 提供文本检测工具（MCP）
- 批量分析 URL 或短文本片段的 AI 生成概率

## 场景标签

 · 领域:内容安全/检测工具

## 证据(README 行号)

> L16: **VirusTotal for AI-generated text.** Paste text, drop in a PDF or Word file, or
> L20: engine. It runs on your own CPU, so nothing you scan leaves your machine.
> L22: It is a free, self-hosted, open-source alternative to hosted AI content

## 星数曲线

```mermaid
xychart-beta
    title "pablocaeg/sloptotal 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 121 --> 326
    line [138, 144, 148, 150, 154, 155, 160, 167, 170, 176, 182, 190, 202, 211, 215, 223, 226, 236, 244, 248, 257, 265, 276, 284, 293, 302, 309]
```

2026-11-25 138 → 2026-12-24 309（+171）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `a0ade91b608b` · [字段定义](../../DATASET.md)*
