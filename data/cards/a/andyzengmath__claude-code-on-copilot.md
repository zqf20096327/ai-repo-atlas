# andyzengmath/claude-code-on-copilot

⭐ 5 · JavaScript · MIT · 推送 2026-12-07 · [GitHub](https://github.com/andyzengmath/claude-code-on-copilot) · 个人维护

**让 Claude Code 经本地代理运行在已有 GitHub Copilot 订阅上**

一个零依赖的本地代理：Claude Code 将请求发到 127.0.0.1:18080，代理转发到 Copilot 的 Anthropic 兼容 /v1/messages 端点并流式返回回复，使用 Copilot 账号的模型目录、配额与计费，无需 Anthropic API key。请求以 Claude 原生格式到达，仅修改 Copilot 会拒绝的少量字段；代理自行应答 WebSearch 工具。安全机制包括仅监听 loopback、随机本地 API key 及 HMAC 证明复用检查。需 Node.js 22+，可选 Docker 运行，支持 macOS/Linux/Windows。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 以 Claude 原生格式直连 Copilot /v1/messages 端点，非格式转换
- 代理自答 WebSearch 工具（默认托管搜索，约 3-10 秒）
- 零依赖，仅用 Node.js 内置模块，无需 npm install
- loopback 监听 + 随机本地 key + HMAC 证明的安全启动器

## 适用场景

- 用已有 Copilot 订阅驱动 Claude Code 而不另购 API key
- 在终端、桌面应用（如 Orca）中统一让 Claude Code 走本地代理
- 在 Windows PowerShell 中为所有新会话持久配置代理环境变量

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L1: Claude Code on Copilot. Run Claude Code on the GitHub Copilot plan you already have: on your machine, Claude Code se
> L9: **Use Claude Code with your GitHub Copilot subscription.** This small proxy runs on your machine and sends Claude Co
> L26:  Request flow. On your machine, Claude Code sends ordinary Anthropic API requests, with ANTHROPIC_BASE_URL set to 1

## 星数曲线

```mermaid
xychart-beta
    title "andyzengmath/claude-code-on-copilot 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-10"]
    y-axis "stars" 3 --> 6
    line [4, 5, 5]
```

2026-12-03 4 → 2026-12-10 5（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 mid · 依据 README sha `a3c3b3f35206` · [字段定义](../../DATASET.md)*
