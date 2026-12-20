# henrique-coder/perplexity-webui-scraper

⭐ 151 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/henrique-coder/perplexity-webui-scraper) · [官网](https://perplexity-webui-scraper.readthedocs.io) · 个人维护

**面向开发者的 Perplexity WebUI 非官方 Python 客户端、CLI、MCP 与 API 服务**

通过 Perplexity 未公开的 WebUI 端点提供会话对话、文件上传与流式输出的非官方客户端，不抓取页面 HTML。提供四种形态：Python 库、生成 wsk_ 会话凭证的 CLI、OpenAI 兼容的 REST API 服务器（FastAPI/Uvicorn）以及把各模型暴露为工具的 MCP 服务器。需 Perplexity 账户的会话 cookie 或 wsk_ 凭证，免费账户仅文本提问，Pro/Max 模型与文件上传需付费账户。README 声明内部 API 可能变动，风险自担。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Python 客户端、CLI、OpenAI 兼容 REST API、MCP 服务器四种形态
- token 命令经邮箱验证生成可逆混淆的 wsk_ 会话凭证
- 模型状态分级：available/unknown/unavailable，非可用状态需 allow_risky_model=True 确认
- Chat Completions 支持流式、base64 图片与线程延续，内置拒绝自主 agent 循环的系统指令

## 适用场景

- 用 OpenAI SDK 调用本地 API 服务器获取 Perplexity 回答
- 给 Claude Desktop 等 AI 客户端配置 Perplexity 模型的 MCP 工具
- 在 Python 脚本中以流式方式查询 Perplexity 会话

## 场景标签

 · 领域:LLM 基础设施/API 接入

## 证据(README 行号)

> L5: Unofficial Python client for Perplexity's WebUI-backed endpoints. It does not scrape page HTML.
> L113: |`perplexity-webui-scraper api`|`api`|Start the OpenAI-compatible REST API server|
> L120: `POST /v1/chat/completions` is the only text-generation endpoint. It is a read-only question-answering mirror of P

## 星数曲线

```mermaid
xychart-beta
    title "henrique-coder/perplexity-webui-scraper 星数(近 11 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-12-02", "2026-12-03", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-20"]
    y-axis "stars" 142 --> 152
    line [143, 144, 145, 144, 145, 146, 148, 149, 150, 151, 151]
```

2026-11-21 143 → 2026-12-20 151（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `981492b0b524` · [字段定义](../../DATASET.md)*
