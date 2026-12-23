# Covai-Labs/JobFoundry

⭐ 13 · JavaScript · AGPL-3.0 · 推送 2026-12-22 · [GitHub](https://github.com/Covai-Labs/JobFoundry) · [官网](https://jobfoundry.covai.org/) · 个人维护

**求职者的本地 AI 求职副手：抓取职位、打分并生成真实定制简历**

由浏览器扩展与本地仪表盘组成的求职流水线：浏览 42+ 求职板与 ATS 平台时自动捕获职位并去重，用 LLM 对每个职位给出 0-100 匹配分与技能差距分析，基于 JSON Resume 生成不含虚构信息的定制 PDF 与 ATS 文本版本，并用看板跟踪从发现到 Offer 的各阶段。可完全本地运行（Ollama 时数据不出机器），亦支持 OpenRouter/OpenAI/Anthropic 云模型。通过 install.sh 一键脚本以 Docker/Podman 部署，亦提供 Linux AppImage 与 Windows/macOS 桌面构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 浏览器扩展在用户登录会话内静默捕获 42+ 求职板与 ATS 平台的职位
- 0-100 匹配评分与技能差距分析，支持 Ollama 本地模型及云 LLM
- 严格 schema 约束下的真实简历定制，输出 PDF 与 ATS 文本版本
- 内置 MCP Server，可从 Claude Desktop/Cursor 查询流水线

## 适用场景

- 在浏览 LinkedIn/Indeed 等网站时自动收集职位并去重
- 根据匹配分筛选高契合职位再投递
- 本地生成针对每个职位的定制简历
- 用看板管理求职进度并查看转化分析

## 场景标签

`网页抓取` `浏览器自动化` `AI 写作` · 领域:效率与自动化

## 证据(README 行号)

> L5: JobFoundry searches major job boards and captures listings across 42+ ATS platforms and boards as you browse, remove
> L64: Every job gets a 0–100 fit score with strengths and gap analysis. Works with **free local models via Ollama**, Open
> L80: Everything runs on your machine. SQLite storage. Zero telemetry. Zero tracking. When using local models via Ollama,

## 星数曲线

```mermaid
xychart-beta
    title "Covai-Labs/JobFoundry 星数(近 4 点)"
    x-axis ["2026-12-13", "2026-12-16", "2026-12-18", "2026-12-23"]
    y-axis "stars" 9 --> 14
    line [10, 12, 13, 13]
```

2026-12-13 10 → 2026-12-23 13（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `235ce51aa9d5` · [字段定义](../../DATASET.md)*
