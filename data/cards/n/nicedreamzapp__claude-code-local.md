# nicedreamzapp/claude-code-local

⭐ 3,731 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/nicedreamzapp/claude-code-local) · [官网](https://nicedreamzapp.github.io/claude-code-local/) · 个人维护

**让 Claude Code 在用量耗尽后无缝切换本地模型继续工作**

一个 Python 代理服务器（proxy/server.py），用 Apple MLX（Linux/Windows 用 llama.cpp）在本地运行开源模型，并以 Anthropic Messages API 格式直接响应 Claude Code，无需 API key 与云端。附带 keepgoing 命令在退出 Claude Code 后于同一终端恢复上一段对话、Native Engine 单文件终端编码 agent、模型自动按内存选型安装，以及语音/浏览器/手机等可选 add-on。要求 Apple Silicon Mac 或 Linux/Windows 机器与 Python 3.12。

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

## 能力要点

- 代理服务器直接说 Anthropic API 格式，无需中间翻译层
- keep going 在同一终端延续 Claude Code 对话
- 按 Mac 内存自动挑选并下载合适模型（8GB 起）
- 语音、浏览器、手机远程等一行命令可选 add-on

## 适用场景

- Claude Code 用量/额度用完时离线继续编码
- 代码不出本机的隐私场景开发
- 在 16GB MacBook 上跑小模型处理单步任务

## 场景标签

`编码 Agent` `推理引擎` · 领域:编码与开发

## 证据(README 行号)

> L50: **In one sentence:** a small Python server (`proxy/server.py`) runs open AI models on your Mac's chip with Apple's 
> L57:  01. What I built. The glue that makes local models usable inside Claude Code

## 星数曲线

```mermaid
xychart-beta
    title "nicedreamzapp/claude-code-local 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 3512 --> 3747
    line [3531, 3536, 3539, 3541, 3554, 3561, 3566, 3570, 3578, 3605, 3624, 3630, 3639, 3643, 3645, 3649, 3654, 3658, 3663, 3664, 3666, 3669, 3670, 3692, 3724, 3728, 3728]
```

2026-11-25 3,531 → 2026-12-24 3,728（+197）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `e0cea0590b45` · [字段定义](../../DATASET.md)*
