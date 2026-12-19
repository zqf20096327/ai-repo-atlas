# melih-unsal/nightskill

⭐ 43 · Python · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/melih-unsal/nightskill) · [官网](https://melih-unsal.github.io/nightskill/) · 个人维护

**让 agent 隔夜学会任意桌面/网页应用，生成 MCP 工具**

nightskill 是一个开源 agent 工具：指向无 API 的 Web 或桌面应用（Linux/Windows/macOS）后，多个探索 agent 在沙箱中通过无障碍树（必要时视觉兜底）遍历应用界面，将学到的操作生成 MCP server 与 Agent Skills，每个工具须在应用新副本上通过测试才发布。运行有 USD 预算控制，支持登录/2FA 会话复用与 CAPTCHA 处理。以 PyPI 包与 Docker Compose 控制室两种方式提供，Claude Code、Codex、Gemini CLI 等 MCP 客户端可直接调用生成的工具。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过无障碍 API 探索应用，视觉仅作兜底且每次调用有日志
- 生成 MCP server 与 Agent Skills，工具在应用新副本上测试后才交付
- 支持 Anthropic/OpenAI/Gemini 及 Ollama、vLLM 本地模型，按角色回退
- 危险按钮标记不点击，运行预算默认 $0.50 可暂停/续跑

## 适用场景

- 为无 API 的内部后台或老式 ERP 生成可被 coding agent 调用的工具
- 让 Claude Code 等 MCP 客户端以工具调用操作桌面应用
- 复用保存的登录与 2FA 会话批量探索内网应用

## 场景标签

`GUI 自动化` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L17: nightskill learns an app once and gives your coding agent tools for it. Point it at a web app, or a desktop app on
> L18: Linux, Windows or macOS. A few agents explore the app in a sandbox, and nightskill turns what they learned into an
> L195: Each role asks for a model as `PROVIDER.TIER`: Anthropic, OpenAI, Gemini, or local models through Ollama or vLLM. 

## 星数曲线

```mermaid
xychart-beta
    title "melih-unsal/nightskill 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-19"]
    y-axis "stars" 35 --> 44
    line [36, 43]
```

2026-12-18 36 → 2026-12-19 43（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `1c74647e9a63` · [字段定义](../../DATASET.md)*
