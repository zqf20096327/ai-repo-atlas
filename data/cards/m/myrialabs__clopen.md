# myrialabs/clopen

⭐ 77 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/myrialabs/clopen) · [官网](https://clopen.myrialabs.dev) · 组织维护

**AI 编码 agent 的自托管一体化工作台（聊天+文件+终端+git）**

运行在本机或服务器、浏览器访问的 AI 编码 agent 工作台。可在一处与 Claude Code、OpenCode、Codex、Copilot、Qwen Code 等 8 个 agent 对话，聊天旁边集成文件编辑（Monaco）、git、终端、实时浏览器预览、多协议数据库客户端与 SSH 等开发工具。提供聊天中途切换 agent、检查点回滚、多账号/用量统计、跨设备同步、Telegram 控制等机制。需 Bun v1.2.12+，Node.js/Deno 不支持；通过 npm 包、一键脚本或 Docker 部署，MIT 许可。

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

- 接入 8 个 AI 编码 agent，聊天中途可切换
- 集成文件编辑、git、终端、实时浏览器预览、数据库客户端、SSH
- 检查点回滚：恢复聊天任意时点及对应文件状态
- 跨设备同步与 Telegram bot 远程控制，凭据加密存储

## 适用场景

- 在一个界面里同时使用多个 AI 编码 agent 写代码
- 在手机上继续电脑上未完成的 AI 编码会话
- 自托管部署，团队或个人集中管理 agent 账号与用量

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L19: Clopen is a workspace for AI coding agents that runs on your own computer or server and opens in any browser. Chat 
> L72: - **Integrations** — Connect a service or any MCP server, with OAuth or your own keys, and choose which tools each 

## 星数曲线

```mermaid
xychart-beta
    title "myrialabs/clopen 星数(近 8 点)"
    x-axis ["2026-12-04", "2026-12-10", "2026-12-17", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26", "2027-01-02"]
    y-axis "stars" 65 --> 78
    line [66, 67, 68, 69, 74, 76, 77, 77]
```

2026-12-04 66 → 2027-01-02 77（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `b1d918a50584` · [字段定义](../../DATASET.md)*
