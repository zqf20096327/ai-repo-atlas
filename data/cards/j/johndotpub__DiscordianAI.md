# johndotpub/DiscordianAI

⭐ 26 · Python · Unlicense · 推送 2026-12-17 · [GitHub](https://github.com/johndotpub/DiscordianAI) · [官网](https://github.com/johndotpub/DiscordianAI) · 个人维护

**接入 OpenAI 兼容与 Perplexity 双后端的 Discord 聊天机器人**

Discord 机器人：按消息在 OpenAI 兼容聊天后端（默认 Ollama Cloud）与 Perplexity Agent API 之间路由，按频道/DM 维护会话历史，并将引用格式化为 Discord 嵌入。机制包括确定性启发式路由门、后端失败降级回退、每后端 HTTP/2 连接池与断路器、健康检查端点、config.ini/环境变量单源配置。要求 Python 3.12+，支持源码安装、启动脚本、systemd 单元与守护模式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Unlicense |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 确定性启发式路由：稳定知识走 OpenAI 兼容后端，实时事实走 Perplexity 并返回引用
- 按频道/DM/线程键控会话历史，跟进消息可继承上一轮后端
- 每后端 HTTP/2 连接池、断路器与登录后健康检查及 HTTP 状态端点
- 启动脚本 discordian.sh 处理 venv 解析与 --install-systemd 生成 systemd 用户单元

## 适用场景

- 在 Discord 服务器频道内 @ 机器人提问实时信息并获取带引用的回答
- 配置混合模式让消息按线索自动分配到本地/云端聊天模型或 Perplexity
- 用 systemd/守护脚本长期部署机器人并做日志轮转

## 场景标签

`聊天机器人` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L23: DiscordianAI is a Discord bot that routes each message to an OpenAI-compatible chat provider or Perplexity, keeps c
> L27: - **Deterministic hybrid routing**: the default heuristic gate decides each message from explicit overrides and bea
> L37: |🧠 **Smart Hybrid**|Requires both clients. Builds one evidence-based routing decision per message, then sends live-

## 星数曲线

```mermaid
xychart-beta
    title "johndotpub/DiscordianAI 星数(近 2 点)"
    x-axis ["2026-11-25", "2026-12-24"]
    y-axis "stars" 25 --> 27
    line [26, 26]
```

2026-11-25 26 → 2026-12-24 26（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `72bf85f30245` · [字段定义](../../DATASET.md)*
