# pablocaeg/sloptotal

⭐ 248 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/pablocaeg/sloptotal) · [官网](https://sloptotal.com) · 个人维护 · 中文 README

**自托管 AI 生成文本检测服务：23 个引擎并行打分，输出一个校准分**

以 Docker 镜像或源码运行的自托管检测服务：粘贴文本、上传 PDF/Word/URL，由 23 个独立检测引擎（神经分类器、统计检验、语言学启发式）并行打分，经校准集成输出 0-100 的 overall_score 与各引擎逐项结果。首个启动下载约 10 GB 模型，运行需约 12 GB 内存，无需 GPU、账号或 API key。另提供 MCP server（三个工具）、JSON API、Chrome 扩展，并在 SlopBench 公开基准上发布准确率数据与已知失效情况（非母语写作者误报、约 80 词以下弱信号等）。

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

- 23/24 个检测引擎并行打分，校准集成输出可逐引擎核查
- 提供 MCP server（analyze_text/analyze_url/check_website_builder），可接入 Claude Code、Cursor、VS Code
- SlopBench 公开基准：1,626 人类文本 + 1,626 AI 文本，附语料与逐样本分数
- 网站检测：识别 Lovable、v0、Bolt 等 AI 应用构建器留下的指纹

## 适用场景

- 在本地或自己服务器上批量检测文本是否为 AI 生成
- 通过 MCP 工具让 AI agent 调用文本/URL 检测
- 检查一个网站是否由 AI 应用构建器（vibe-coded）生成
- 为检测研究复现基准数据（语料与逐样本分数公开）

## 场景标签

 · 领域:AI 内容检测/文本分析

## 证据(README 行号)

> L17: give it a URL. Twenty-three independent AI detectors (neural classifiers,
> L29: **Try it:** sloptotal.com · **Run locally:** `docker run -d --name sloptotal -p 8000:8000 -v sloptotal-models:/app/
> L154: - **CPU-only is fine.** Auto-detects your hardware; a GPU is optional. Loaded

## 星数曲线

```mermaid
xychart-beta
    title "pablocaeg/sloptotal 星数(近 26 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 109 --> 256
    line [121, 125, 127, 129, 132, 133, 134, 138, 144, 148, 150, 154, 155, 160, 167, 170, 176, 182, 190, 202, 211, 215, 223, 226, 236, 244]
```

2026-11-17 121 → 2026-12-16 244（+123）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `24f4b3dfac49` · [字段定义](../../DATASET.md)*
