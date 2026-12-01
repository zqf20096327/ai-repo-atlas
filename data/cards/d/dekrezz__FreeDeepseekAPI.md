# dekrezz/FreeDeepseekAPI

⭐ 54 · JavaScript · Apache-2.0 · 推送 2026-11-04 · [GitHub](https://github.com/dekrezz/FreeDeepseekAPI) · 个人维护

**把免费 DeepSeek 网页账号转成本地 OpenAI 兼容 API 的代理工具**

在本地运行的代理服务：通过 Chrome 登录免费的 chat.deepseek.com 账号，将其转为本地 API 端点（127.0.0.1:9655/v1），OpenAI/Anthropic 兼容格式。提供 dashboard 网页界面、多账号管理、网页搜索开关与 thinking 模式两个模型变体；一键为 Claude Code、Codex、Cursor 等编码代理添加接入配置。依赖 Node.js 18+、Git 与 Chrome，无 npm 依赖。README 明确非官方项目，且账号存在被封禁风险，登录凭据存储于本地文件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 免费 DeepSeek 网页账号转为本地 OpenAI 兼容 API
- 一键为 Claude Code、Codex、Cursor 等编码代理添加配置
- 多账号管理与单登录串行排队降低封禁风险
- 提供 dashboard 界面与 doctor 诊断命令

## 适用场景

- 在不购买 API key 的情况下让编码工具接入 DeepSeek
- 给 Open WebUI 等本地应用添加 DeepSeek 模型
- 管理多个 DeepSeek 账号轮流使用

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L16: FreeDeepseekAPI runs on your computer and turns your free chat.deepseek.com account into a local API. Any app that 
> L38: |Base URL|`http://127.0.0.1:9655/v1`|

## 星数曲线

```mermaid
xychart-beta
    title "dekrezz/FreeDeepseekAPI 星数(近 16 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-20", "2026-11-21", "2026-11-26", "2026-11-27", "2026-11-29", "2026-12-01"]
    y-axis "stars" 19 --> 57
    line [24, 26, 27, 29, 31, 22, 42, 44, 45, 46, 48, 50, 52, 53, 54, 54]
```

2026-10-29 24 → 2026-12-01 54（+30）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `8eb1619635d5` · [字段定义](../../DATASET.md)*
