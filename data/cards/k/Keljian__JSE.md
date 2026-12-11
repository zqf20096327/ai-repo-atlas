# Keljian/JSE

⭐ 31 · Python · NOASSERTION · 推送 2026-11-25 · [GitHub](https://github.com/Keljian/JSE) · [官网](https://ko-fi.com/keljian) · 个人维护

**本地优先的求职全流程桌面助手：抓取职位、本地 LLM 匹配并生成申请材料**

Electron+React 桌面应用，底层为 Python worker 与 SQLite 存储。功能覆盖职位抓取（插件化爬虫，可由本地 LLM 自修复）、分级 LLM 职位评估、将用户历史申请挖成证据片段的 RAG 知识库、个人风格申请文档生成、Kanban 申请流水线、面试反馈跟踪与市场分析。默认通过 LM Studio/Ollama 等本地 OpenAI 兼容服务运行，也可接托管模型（文档生成需云端凭据）。当前打包版为未签名 beta，提供 Windows/macOS/Ubuntu 安装包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 本地优先：匹配/评估可完全离线运行，数据全部存储在本机
- 片段引擎：从历史简历与求职信挖掘带证据锚定的片段，按面试结果加权
- 三级分级 LLM 评估管线，围绕单槽位本地模型限量调度
- 爬虫自修复：本地模型提出修复方案，试运行通过后才应用，可回滚

## 适用场景

- 在本地管理多个求职方向的职位搜索与打分
- 用自己的文风批量生成定制申请材料
- 跟踪申请转化率并据此校准匹配分数
- 分析本地招聘市场与简历缺口

## 场景标签

`网页抓取` `RAG` `AI 写作` · 领域:效率与自动化

## 证据(README 行号)

> L3: A local-first desktop assistant for the whole job hunt: find listings, score them against one or more career lanes, 
> L17: JSE is an Electron and React desktop app over a Python worker, with SQLite for storage and a provider layer that ta
> L88: - **Local-first.** Settings, documents, database, browser profiles, and backups all live on your machine, and match

## 星数曲线

```mermaid
xychart-beta
    title "Keljian/JSE 星数(近 3 点)"
    x-axis ["2026-11-12", "2026-12-09", "2026-12-11"]
    y-axis "stars" 29 --> 32
    line [30, 31, 31]
```

2026-11-12 30 → 2026-12-11 31（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `97c022bc4668` · [字段定义](../../DATASET.md)*
