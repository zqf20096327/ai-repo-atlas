# condrdev/condr

⭐ 124 · Rust · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/condrdev/condr) · [官网](https://condr.dev) · 组织维护

**多编码 Agent 统一窗口工作台：断线可续接**

由 Server（后台托管终端进程与 agent 状态）与 Client（原生桌面应用）两部分构成的应用：在单窗口中并排运行 Claude Code、Codex 及任意命令行程序，支持本地与远程。提供会话保持（关窗/断网后任务继续）、SSH/P2P/直连三种远程接入、agent 状态侧边栏、git worktree 隔离、基于 Ghostty 终端核心的真终端、手机端 App 配对管理，agent 也可驱动 Condr 自建窗格并互派任务。Rust 原生实现，无 Electron。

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

- Server/Client 架构：关闭窗口或断网后 agent 与长任务持续运行
- SSH、Direct 与零配置 P2P（NAT 穿透）三种远程接入方式
- 每个 agent 独立 git worktree，含 ignored 文件复制与清理
- 基于 Ghostty libghostty-vt 的原生终端，Rust 编写无 Electron

## 适用场景

- 在一个窗口同时管理本地与远程的多个编码 agent
- 笔记本合盖或断网后任务继续，回来接着用
- 手机上查看 agent 进展、回复权限请求

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L18: Condr is a lightweight app built for running many agents together and managing their terminals. Run Claude Code, Co
> L22: - **Server**: a service that stays running in the background. It hosts every terminal process and every agent's sta

## 星数曲线

```mermaid
xychart-beta
    title "condrdev/condr 星数(近 11 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 8 --> 134
    line [18, 19, 27, 61, 65, 70, 81, 105, 110, 124, 124]
```

2026-12-04 18 → 2027-01-02 124（+106）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `d6726440fe01` · [字段定义](../../DATASET.md)*
