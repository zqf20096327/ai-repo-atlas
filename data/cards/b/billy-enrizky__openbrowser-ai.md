# billy-enrizky/openbrowser-ai

⭐ 460 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/billy-enrizky/openbrowser-ai) · [官网](https://docs.openbrowser.me/) · 个人维护

**面向开发者的 LLM 驱动浏览器自动化框架，自主完成导航/抓取/表单**

OpenBrowser 是一个浏览器自动化框架，结合 CDP（Chrome DevTools Protocol）直连与 CodeAgent 架构：LLM 在持久化命名空间中编写并执行 Python 代码，自主导航、交互并抽取网页信息。功能包括 15 家 LLM 提供商接入、MCP Server（供 Claude Desktop/Claude Code/Codex 等调用）、CAPTCHA 检测与可选人机/付费求解交接、CLI 常驻守护进程、批量抓取、会话录制回放与视频录制。需 Python 3.12+；云控制台（cookie 保存、定时任务）为托管版功能，需等待名单。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- CodeAgent 架构：LLM 写 Python 代码在持久命名空间中执行
- MCP Server 支持 Claude Desktop、Claude Code、Codex 等 AI 助手接入
- 本地 CAPTCHA 检测与可选交互式/音频求解（含 2Captcha/CapSolver 密钥路径）
- 会话录制可回放并导出为 Jupyter notebook 或爬虫代码

## 适用场景

- 批量抓取电商商品页数据
- 自动化填写网页表单或预订流程
- 让 Claude Code 等 AI 助手通过 MCP 控制浏览器
- 录制浏览器操作并导出为可复用脚本

## 场景标签

`浏览器自动化` `网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L36: **AI-powered browser automation using CodeAgent and CDP (Chrome DevTools Protocol)**
> L38: OpenBrowser is a framework for intelligent browser automation. The framework combines direct CDP communication with
> L52: - **15 LLM Providers** - OpenAI, Anthropic, Google, Groq, AWS Bedrock, Azure, Ollama, DeepSeek, Cerebras, OpenRoute

## 星数曲线

```mermaid
xychart-beta
    title "billy-enrizky/openbrowser-ai 星数(近 17 点)"
    x-axis ["2026-11-26", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 261 --> 478
    line [279, 280, 290, 334, 379, 405, 421, 437, 448, 450, 453, 455, 456, 457, 456, 457, 460]
```

2026-11-26 279 → 2026-12-26 460（+181）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `bcfed6198ba8` · [字段定义](../../DATASET.md)*
