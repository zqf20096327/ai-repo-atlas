# condrdev/condr

⭐ 61 · Rust · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/condrdev/condr) · [官网](https://condr.dev) · 组织维护 · 中文 README

**一窗运行管理多个编码 agent 的本地/远程终端工作区**

由 Server 与 Client 两部分组成：Server 后台驻留托管终端进程与各 agent 状态，断网或关窗后任务继续；Client 为 Rust 编写的原生桌面应用，可连接并管理多台 Server。支持本地与远程（SSH/P2P 打洞/直连加密）agent 统一查看，提供 agent 状态侧边栏、git worktree 隔离、基于 Ghostty 的真实终端、跨端粘贴与移动端 App（早期预览）。通过安装包或脚本分发，Apache 2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Server 后台驻留，断连后 agent 任务继续运行并可恢复
- 内置 SSH、零配置 P2P（NAT 打洞）与直连（Noise_IKpsk2 加密）三种远程接入
- 基于 Ghostty 终端核心的真实终端，Rust 原生无 Electron
- agent 可驱动界面：自建面板、跨面板派发任务、agent 间协作

## 适用场景

- 在多个项目里并行运行 claude/codex 等命令行编码 agent
- 把长任务放在远程服务器上，笔记本合盖后继续跑
- 用手机随时查看并回复家中电脑上的 agent

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L18: Condr is a lightweight app built for running many agents together and managing their terminals. Run Claude Code, Co
> L22: - **Server**: a service that stays running in the background. It hosts every terminal process and every agent's sta
> L23: - **Client**: a fast, native desktop app. It's a view you can attach at any time, and it connects to and manages se

## 星数曲线

```mermaid
xychart-beta
    title "condrdev/condr 星数(近 6 点)"
    x-axis ["2026-11-26", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-24", "2026-12-25"]
    y-axis "stars" 9 --> 65
    line [13, 17, 18, 19, 27, 61]
```

2026-11-26 13 → 2026-12-25 61（+48）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `991713887d91` · [字段定义](../../DATASET.md)*
