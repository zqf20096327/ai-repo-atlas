# foursecondfivefour/NerveForge

⭐ 5 · Python · MIT · 推送 2026-12-04 · [GitHub](https://github.com/foursecondfivefour/NerveForge) · 个人维护

**将 Arena.ai 代理连接到本机执行命令与构建的自托管网桥**

纯 Python 标准库实现的自托管网桥（接收网关），让运行在云端的 Arena.ai Agent 通过 HTTPS 隧道以远程终端方式操作用户的 Linux/Windows/macOS/Android(Termux) 机器：执行任意 shell 命令、读写文件、构建项目与运行工具链。提供 Web 面板、12 项逆向/取证技能（SKILL.md 格式）、24 个工具目录与一键安装器、双向 MCP 支持，通过 Cloudflare Quick Tunnel / Tailscale Funnel / 本地三种隧道暴露服务，用 bearer token 与限时 passphrase 控制完全访问。README 警告该方案会向持有令牌者开放主机命令执行，建议在工作机或一次性测试机使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 Linux、Windows 10/11、Android (Termux) 三个平台
- 零运行时依赖：纯 Python 3.10+ 标准库，无第三方 pip 包
- 12 项逆向工程/取证技能与 24 个带一键安装的工具目录
- 双向 MCP：12 个预设作为客户端，网桥自身也可作 MCP 服务器

## 适用场景

- 让 Arena.ai 云端代理远程在我的机器上跑命令、读日志并修复构建错误
- 为逆向工程代理一键准备 jadx、radare2 等工具并声明哪些技能可用
- 把本机的技能和工具通过 MCP 暴露给另一个代理使用

## 场景标签

`编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L7: **NerveForge** is a fast, asynchronous, lightweight bridge (a receiving gateway) between the
> L11: It lets an agent running in a cloud container work with your machine as a remote terminal:
> L28: - **Direct Arena.ai integration:** the agent connects over a secure HTTPS tunnel and can write

## 星数曲线

```mermaid
xychart-beta
    title "foursecondfivefour/NerveForge 星数(近 3 点)"
    x-axis ["2026-12-17", "2026-12-21", "2026-12-22"]
    y-axis "stars" 2 --> 6
    line [3, 5, 5]
```

2026-12-17 3 → 2026-12-22 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `bc43f61649ed` · [字段定义](../../DATASET.md)*
