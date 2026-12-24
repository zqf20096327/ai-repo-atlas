# Wayn-Git/Amethyst

⭐ 60 · JavaScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/Wayn-Git/Amethyst) · [官网](https://vault-silk-nine.vercel.app) · 个人维护

**本地优先的个人 AI 助手系统：一个 agent 管理文件、任务与日历**

基于 Python 3.11+ / FastAPI / SQLite / React 19 的本地优先个人系统，单一 agent 循环（reason→act→observe）流式输出并追踪每次工具调用，写入或执行前需用户按操作级别批准。连接日历、邮件、任务、文件与 MCP 连接器，所有保存内容进入可语义检索的 Library（纯 markdown 存储）。通过 Ollama 使用本地模型实现零云端运行，或配置 21 个云端 provider 预设。提供三平台桌面安装包、AppImage、源码运行与 Docker 部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 操作级权限门：批准读操作不等于批准写操作，shell 工具沙箱运行
- Library 八种捕获路径（URL/书签/手机分享/Instagram/agent 等）统一入一个搜索索引
- 支持 stdio/SSE/streamable HTTP 的任意 MCP server 注册进统一工具注册表
- Ollama 本地模型开箱即用，另附 21 个云端 provider 预设

## 适用场景

- 本地零云端环境下用个人 agent 管理任务、日历与笔记
- 聚合网页、视频、文章到统一知识库并语义检索
- 通过定时 prompt 自动化执行周期性任务并保留运行历史

## 场景标签

`AI 助手` `知识库管理` · 领域:对话与助手

## 证据(README 行号)

> L5: **One AI interface to your apps, information, tasks and tools.**
> L7: A local-first personal operating system. One FastAPI backend, one React
> L103: - **Reason → act → observe.** The Director picks the tools; you watch it work.
> L178: Works with local Ollama out of the box, plus 21 provider presets: OpenAI,

## 星数曲线

```mermaid
xychart-beta
    title "Wayn-Git/Amethyst 星数(近 6 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-03", "2026-12-05", "2026-12-16", "2026-12-24"]
    y-axis "stars" 59 --> 64
    line [62, 63, 62, 61, 60, 60]
```

2026-11-25 62 → 2026-12-24 60（-2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `c40b4728ffd7` · [字段定义](../../DATASET.md)*
