# billy-enrizky/openbrowser-ai

⭐ 448 · Python · MIT · 推送 2026-12-14 · [GitHub](https://github.com/billy-enrizky/openbrowser-ai) · [官网](https://docs.openbrowser.me/) · 个人维护

**用 LLM 写代码驱动 CDP 的浏览器自动化框架**

Python 编写的浏览器自动化框架，结合 Chrome DevTools Protocol 直连与 CodeAgent 架构：LLM 在持久命名空间中生成并执行 Python 代码，自主完成页面导航、交互与信息抽取。提供 CLI 常驻守护进程、批量抓取、工作流录制回放、视频录制、CAPTCHA 检测与人机交接、MCP Server 及插件/技能包。支持 15 家 LLM 供应商与本地模型，通过 pip/brew/uv/源码安装，要求 Python 3.12+。托管版提供云端面板但需加入等待名单。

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

- CodeAgent 架构：LLM 在持久命名空间中写 Python 代码操作浏览器
- 原生 CDP 直连通信，支持 Chromium 系浏览器自动检测
- CAPTCHA 本地分类检测与 opt-in 的 2Captcha/CapSolver/音频转写处理
- MCP Server 供 Claude Desktop/Claude Code/Codex 等接入，含 8 个引导技能包

## 适用场景

- 自动化抓取电商商品页面数据
- 自动填写网页表单或预订流程
- 批量抓取多 URL 并输出 JSON/JSONL
- 通过 MCP 把浏览器操作接入 AI 助手

## 场景标签

`浏览器自动化` `网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L30: **AI-powered browser automation using CodeAgent and CDP (Chrome DevTools Protocol)**
> L32: OpenBrowser is a framework for intelligent browser automation. The framework combines direct CDP communication with
> L46: - **15 LLM Providers** - OpenAI, Anthropic, Google, Groq, AWS Bedrock, Azure, Ollama, DeepSeek, Cerebras, OpenRoute

## 星数曲线

```mermaid
xychart-beta
    title "billy-enrizky/openbrowser-ai 星数(近 8 点)"
    x-axis ["2026-11-15", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14"]
    y-axis "stars" 264 --> 452
    line [279, 280, 290, 334, 379, 405, 421, 437]
```

2026-11-15 279 → 2026-12-14 437（+158）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 mid · 依据 README sha `69e9afe95649` · [字段定义](../../DATASET.md)*
