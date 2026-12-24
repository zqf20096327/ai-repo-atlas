# yetone/magpie

⭐ 51,616 · Go · MIT · 推送 2026-12-23 · [GitHub](https://github.com/yetone/magpie) · [官网](https://usemagpie.ai) · 个人维护 · 中文 README

**把多个订阅计划聚合成本地网关，供任意 AI agent 使用**

本地运行的聚合网关应用：将用户已付费的多个订阅计划（Claude、ChatGPT、Copilot、GLM Coding Plan、Kimi Code 等）、按量计费密钥和本地模型统一池化，通过 127.0.0.1:3425 网关以 OpenAI Chat/Responses、Anthropic Messages 和 Gemini 协议对外提供，并改写各 agent 的配置文件完成接入。支持路由组在配额耗尽时自动切换账号或模型（smart/order/rotate/usage/pace 模式），可选本地隐私脱敏，默认关闭。提供菜单栏应用、窗口、TUI、Web UI、CLI、Docker 与 Termux 形态，支持 macOS/Windows/Linux。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 0.7 天,年发版 89,126 位贡献者
- 涨星:近 1 天 **+1,002**(自 20261016 起算)
- 平台:WINDOWS / MACOS / LINUX / ANDROID / WEB · 协议:MCP / OLLAMA

## 能力要点

- 本地网关翻译 OpenAI/Anthropic/Gemini 三类协议，含流式、工具调用与推理
- 路由组多模式故障切换：配额耗尽自动转到下一账号或模型
- 可选本地脱敏：密钥/邮箱等在本机替换为占位符并回填，支持流式与工具参数
- 读取 agent 已有登录态识别订阅账号，可关闭（环境变量或设置）

## 适用场景

- 在 Claude Code 里使用 ChatGPT 订阅里的模型
- 一个计划配额用完自动切到下一个账号或模型
- 统一管理多个 provider 的密钥并按 agent 分配模型
- 对发往厂商的 prompt 做本地敏感信息脱敏

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L27: Each agent keeps its model in its own file, in its own format, with its own keys and base URLs. A subscription you 
> L77: The gateway at `127.0.0.1:3425` speaks OpenAI Chat, OpenAI Responses, Anthropic Messages and Gemini, and translates
> L79:  How magpie fits together: your agents send requests to the magpie gateway at 127.0.0.1:3425, which routes them thr

## 星数曲线

```mermaid
xychart-beta
    title "yetone/magpie 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 39372 --> 52729
    line [40485, 41464, 42006, 42510, 42860, 43214, 43855, 44739, 45268, 45723, 45983, 46204, 46660, 47322, 47730, 47981, 48182, 48493, 48997, 49261, 49870, 50212, 50458, 50700, 51038, 51317, 51616]
```

2026-11-25 40,485 → 2026-12-24 51,616（+11,131）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `39de75bf4a92` · [字段定义](../../DATASET.md)*
