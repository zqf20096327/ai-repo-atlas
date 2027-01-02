# microsoft/entrabot

⭐ 14 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/microsoft/entrabot) · [官网](https://microsoft.github.io/entrabot/) · 组织维护

**给设备本地 AI agent 配置 Entra 身份的 MCP 服务器**

Python MCP 服务器，为设备本地 agent 提供 Entra Agent ID 与 Agent User：脚本自动在 Entra 中预配 Blueprint、Agent Identity、Agent User，上传自签证书并分配 Teams 许可；agent 以自身证书凭据登录，用自有账户收发 Teams 消息、使用邮箱与 Microsoft 365 文件并写审计事件，操作与启动者人类在登录日志中区分。本地 MCP 服务器通过 stdio 与 Claude Code、Copilot CLI 等 MCP 客户端通信。限制：Agent User 仅限 Microsoft Frontier 预览租户；未发布到 npm/pypi，需克隆源码运行。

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

- 三跳证书链：Blueprint token → Agent Identity token → Agent User token，无客户端密钥传输
- Claude Code 支持频道推送，Teams 消息与邮件作为系统提醒直接进入对话；其他主机退化为轮询读取
- 每次发送/创建/共享/删除前写入本地审计日志
- 提供幂等安装脚本，密钥存于 OS keychain（Keychain/CNG/Secret Service）

## 适用场景

- 让 Teams 中的 agent 以自身身份收发消息并被归因
- 对 agent 账户应用条件访问策略以限制其权限
- 在 Microsoft 365 上构建需要独立安全身份的 agent

## 场景标签

 · 领域:AI agent 基础设施/身份与安全

## 证据(README 行号)

> L3: Entrabot is a Python MCP server that gives a device-local agent its own Entra **Agent ID** and **Agent User**. The a
> L21: A device-local MCP server that turns an LLM agent into a first-class principal in Microsoft Entra. Three things cha
> L27: It is for developers building agents on Microsoft 365 who want the security posture to match the architecture. The 

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/entrabot 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-06", "2026-12-31", "2027-01-02"]
    y-axis "stars" 11 --> 15
    line [12, 13, 14, 14]
```

2026-12-03 12 → 2027-01-02 14（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `37051f272dfc` · [字段定义](../../DATASET.md)*
