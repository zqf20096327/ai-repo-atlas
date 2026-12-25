# olegpustovit/agentpack

⭐ 18 · Rust · MIT · 推送 2026-12-24 · [GitHub](https://github.com/olegpustovit/agentpack) · [官网](https://olegpustovit.github.io/agentpack) · 个人维护

**为编码 agent 固定技能/插件/MCP 版本的清单与锁文件管理工具**

以项目清单（agentpack.toml）与锁文件（pack.lock）管理编码 agent 使用的技能、插件与 MCP 服务器，提交到仓库即可让团队获得一致的固定版本。提供 CLI（ap 命令）从 GitHub 添加技能并同步；提供 macOS 应用作为网关控制面，可查看与控制会话、管理包库，支持邮箱注册与账号登录。内置多个编码 agent 的启动器，参数透传给 agent。安装方式含 macOS DMG、安装脚本与 Homebrew cask。README 声明为 pre-release 软件，CLI 行为与锁文件格式可能在版本间变动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- agentpack.toml + pack.lock 固定技能/插件/MCP 服务器版本供团队共享
- ap add 从 GitHub 添加技能，ap sync 同步
- 网关控制面跨机器查看与控制 agent 会话、管理包库
- 一套启动器命令适配多个编码 agent

## 适用场景

- 团队共享同一套 agent 技能配置，避免环境漂移
- 在一个界面查看并控制多台机器上的 agent 会话
- 为不同编码 agent 统一管理技能与 MCP 服务器

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: Pin skills, plugins, and MCP servers for your coding agents. Agentpack stages the same packages for your team from `
> L45: Commit `agentpack.toml` and `pack.lock` to share the same pins with your team. Install and sign in to your coding a

## 星数曲线

```mermaid
xychart-beta
    title "olegpustovit/agentpack 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-12-03", "2026-12-25"]
    y-axis "stars" 16 --> 19
    line [17, 18, 18]
```

2026-11-26 17 → 2026-12-25 18（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `488ef00b9e79` · [字段定义](../../DATASET.md)*
