# None9527/NofyAgents

⭐ 39 · Rust · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/None9527/NofyAgents) · 个人维护 · 中文 README

**为自主 AI Agent 提供持久执行与沙箱隔离的 Rust 微内核**

Nofy 定位为 Agent-Native OS 的种子：用户态 Rust 微内核包含持久执行（SQLite WAL 事件日志与崩溃后精确恢复）、独立 nofy-proc-daemon 进程/PTY 隔离（Linux namespaces、Landlock、seccomp）、不可绕过的 PolicyFloor 权限下限、令牌记账，以及统一的 nofy.kernel syscall ABI（43 个 SDK 操作，CLI/HTTP/MCP 同构）。可变 userland 通过声明式补丁在 SandboxVerifier、A/B eval 与自动回滚门控下自演进。Linux 为主目标平台，macOS/Windows 隔离受限；当前为开发者预览阶段。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 统一 nofy.kernel ABI：43 个 SDK 操作在 CLI/HTTP/MCP/进程内 SDK 间 100% 同构
- nofy-proc-daemon 提供 PTY 存活 SIGKILL、零僵尸的进程隔离与恢复
- 门控自演进（RSI）：隔离验证、A/B 评估、原子提升与自动回滚
- 内置 OpenAI/Anthropic 协议模块，支持云端与本地 OpenAI 兼容推理服务器

## 适用场景

- 让自主 Agent 长时运行且崩溃后可精确恢复会话
- 给多 Agent 并发执行加沙箱隔离与预算/权限硬约束
- 作为低上下文开销的 MCP 服务器接入编码客户端
- 在门控与回滚机制下进行可控的 Agent 自我改进实验

## 场景标签

`Agent 框架` `多智能体` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5: Nofy is neither a bare-metal kernel replacing Linux nor another prompt-chaining agent framework. It is a **user-spac
> L52: 6. **Provider-Agnostic Model Support (Cloud & Local LLMs)**
> L126: - **Linux-first confinement**: Full namespace + Landlock + seccomp isolation targets Linux; macOS/Windows run with

## 星数曲线

```mermaid
xychart-beta
    title "None9527/NofyAgents 星数(近 2 点)"
    x-axis ["2026-11-23", "2026-12-22"]
    y-axis "stars" 38 --> 40
    line [39, 39]
```

2026-11-23 39 → 2026-12-22 39（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `c5d9f7eba115` · [字段定义](../../DATASET.md)*
