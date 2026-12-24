# pablocaeg/sloptotal

⭐ 322 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/pablocaeg/sloptotal) · [官网](https://sloptotal.com) · 个人维护

**自托管 AI 文本检测器：23 个引擎并行打分出一个校准结论**

自托管的 AI 生成文本检测服务：粘贴文本、上传 PDF/Word/网页 URL，23 个独立检测引擎（DeBERTa/RoBERTa 分类器、Binoculars、Fast-DetectGPT、GLTR、困惑度与套话启发式）并行评分，经校准集成输出单一报告并逐引擎可查。全部在本地 CPU 运行，扫描内容不出本机，无需 API key。提供 Docker 一键运行、JSON API、MCP 工具及 Python/Node/Go/Ruby 客户端。准确率数据基于自建的 SlopBench 公开基准（1,626 人类文本 + 1,626 AI 文本）发布，支持 10 种语言，并自述不足（非母语写作者误报、80 词以下弱信号、humanizer 逃逸约半数）。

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

- 23 个检测引擎并行评分，校准集成输出单一分数，逐引擎可查
- 自建 SlopBench 公开基准（1,626 人类 + 1,626 AI 文本）上测量并发布准确率与失败案例
- Site check 检测 Lovable/v0/Bolt 等 AI 应用构建器留在部署站点中的指纹
- 提供 MCP 工具（analyze_text/analyze_url/check_website_builder）供 AI agent 调用

## 适用场景

- 自托管检测文本/文档/网页是否为 AI 生成，数据不出本机
- 编辑或平台批量检查投稿内容的 AI 生成情况
- 检查一个网站是否由 AI 应用构建器生成
- 为 AI agent 接入文本检测工具（MCP/REST API）

## 场景标签

 · 领域:内容检测/安全审核

## 证据(README 行号)

> L16: **VirusTotal for AI-generated text.** Paste text, drop in a PDF or Word file, or
> L20: engine. It runs on your own CPU, so nothing you scan leaves your machine.
> L164: on. SlopTotal is measured on SlopBench: 1,626 human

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `b31d6600c486` · [字段定义](../../DATASET.md)*
