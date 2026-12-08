# mxyhi/token_proxy

⭐ 95 · Go · MIT · 推送 2026-12-07 · [GitHub](https://github.com/mxyhi/token_proxy) · 组织维护 · 中文 README

**本地 AI API 网关：统一管理多订阅与密钥供多 agent 共用**

运行在用户机器上的本地 AI API 网关（127.0.0.1:9208），把用户付费的多个订阅与 API key 汇入一个池：为各 agent 重写配置以切换模型，账号额度耗尽时按 smart/order/rotate/usage/pace 等模式在路由组内自动切换；网关支持 OpenAI Chat、OpenAI Responses、Anthropic Messages 与 Gemini 格式并互相转换；另提供本地敏感信息掩码、用量统计（SQLite）、插件机制，以及 Claude Code / Codex 等的一键配置。提供 macOS/Windows/Linux 安装包，Linux 需 GTK 3 与 WebKitGTK 4.1；本分支不发布 Docker/Nix/Termux 分发。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地网关支持 OpenAI Chat/Responses、Anthropic Messages、Gemini 格式互转，含流式、工具调用与推理
- 路由组多种切换模式（smart/order/rotate/usage/pace）与意图路由
- 默认关闭的本地隐私掩码：密钥/密码/邮箱在请求发出前替换、回复中还原
- 订阅发现通过读取 Claude Code/Codex 等本地登录文件，可关闭

## 适用场景

- 让一个 agent 使用为其他 agent 购买的订阅额度
- 多 provider 多账号环境下避免单个配额耗尽导致报错
- 在本地掩码提示中的密钥后再发给厂商
- 从终端一条命令把 Claude Code/Codex 接到指定模型

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L43: Each agent keeps its model in its own file, in its own format, with its own keys and base URLs. A subscription you 
> L93: The gateway at `127.0.0.1:9208` speaks OpenAI Chat, OpenAI Responses, Anthropic Messages and Gemini, and translates
> L95:  How magpie fits together: your agents send requests to the magpie gateway at 127.0.0.1:9208, which routes them thr

## 星数曲线

```mermaid
xychart-beta
    title "mxyhi/token_proxy 星数(近 5 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-13", "2026-12-03", "2026-12-08"]
    y-axis "stars" 92 --> 96
    line [94, 93, 94, 95, 95]
```

2026-11-08 94 → 2026-12-08 95（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `ad86f51dab85` · [字段定义](../../DATASET.md)*
