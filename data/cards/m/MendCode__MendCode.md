# MendCode/MendCode

⭐ 8 · TypeScript · Apache-2.0 · 推送 2026-12-13 · [GitHub](https://github.com/MendCode/MendCode) · [官网](https://www.mendcode.dev/) · 个人维护

**终端编码 agent：守护进程托管会话，多引擎统一界面**

以守护进程承载编码 agent 会话的终端工具：关闭窗口后任务继续运行，可从任意终端（含远程 TLS 连接）重新接入。自带原生引擎，也可将 Claude Code、Codex、ACP agent 和 pi 作为引擎驱动；将代码索引为图以定位符号及调用点（精确到 file:line），对长对话做压缩并保留摘要便签，提供可读可编辑的记忆区，并对拉取请求做两遍审查（一遍找缺陷、一遍反驳）。会话存于数据目录，升级只替换二进制；/env 将凭据存入 AES-256-GCM 加密库，/privacy 可加密本地聊天数据库。安装走 shell/PowerShell 脚本，带 SHA256 与 cosign 签名校验。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 守护进程托管会话，终端关闭后回合继续运行，支持远程 TLS 只读接入
- 同一界面驱动原生引擎及 Claude Code、Codex、ACP、pi
- 代码图索引：以 file:line 回答符号位置与调用关系
- PR 双遍审查、对话压缩便签、可编辑记忆与 areas/profiles 配置

## 适用场景

- 关闭终端后让编码任务继续跑，之后从任意终端接回
- 用已付费的 ChatGPT/Claude Code/Codex 登录驱动编码 agent
- 大型仓库中让模型按代码图精准定位符号而非全量阅读
- 对拉取请求做找缺陷加反驳的两遍自动审查

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L9:  As little or as much coding agent as you want: in the terminal, with sessions that outlive the window.
> L24: One daemon keeps your sessions; any number of terminals attach to them. MendCode runs its own native engine with th
> L25: you connect, or drives Claude Code, Codex, ACP agents and pi behind the same screen. It indexes your code into a gr

## 星数曲线

```mermaid
xychart-beta
    title "MendCode/MendCode 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-12", "2026-12-14"]
    y-axis "stars" 2 --> 9
    line [3, 7, 8, 8]
```

2026-12-04 3 → 2026-12-14 8（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `dd74c016376f` · [字段定义](../../DATASET.md)*
