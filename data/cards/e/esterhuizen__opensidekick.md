# esterhuizen/opensidekick

⭐ 21 · JavaScript · MIT · 推送 2026-11-07 · [GitHub](https://github.com/esterhuizen/opensidekick) · 个人维护

**自带模型的 Chrome 侧边栏 AI 浏览器代理扩展**

以 Manifest V3 Chrome 扩展形式运行的浏览器代理，驻留在侧边栏读取当前页面并执行点击、输入、填表、跨标签页导航等操作。通过 OpenAI 兼容 /chat/completions 或 Anthropic Messages API 接入任意服务商，支持 OpenRouter、OpenAI、Claude、Gemini、Groq、Venice AI 及 Ollama/LM Studio 本地模型，API key 保存在浏览器本地。提供三档自主权模式、限定站点模式、支付/删除操作强制确认、页面变更防护与提示注入标记等安全层，另有工作流录制回放、定时任务、MCP 工具服务器接入。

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

- 接入任意模型：OpenAI 兼容协议与 Anthropic Messages API 双协议，含 Ollama/LM Studio 本地模型
- 三档自主权模式与限定站点模式，支付/删除类点击强制确认
- 支持多标签页操作、视觉截图理解与页面工作流录制回放
- 可连接远程 MCP 工具服务器，并允许本地编码代理通过桥接驱动浏览器

## 适用场景

- 让 AI 代理代我填写表单、点击页面、跨标签完成浏览器任务
- 用自己的 API key 或本地模型在浏览器里跑代理，不走第三方中间服务
- 录制一次操作流程，之后让代理在新页面上智能重放
- 让 Claude Code/Cursor 等 MCP 客户端驱动我的真实浏览器执行操作

## 场景标签

`浏览器自动化` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: **OpenSidekick is an open-source AI agent that lives in Chrome's side panel, reads
> L63: - **Any provider, any model** via two protocols:
> L68: - **Safety layer** — three autonomy modes: **plan-first** (the agent proposes a

## 星数曲线

```mermaid
xychart-beta
    title "esterhuizen/opensidekick 星数(近 6 点)"
    x-axis ["2026-11-26", "2026-12-06", "2026-12-09", "2026-12-16", "2026-12-22", "2026-12-25"]
    y-axis "stars" 18 --> 23
    line [19, 20, 21, 22, 21, 21]
```

2026-11-26 19 → 2026-12-25 21（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `658c29826630` · [字段定义](../../DATASET.md)*
