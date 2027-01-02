# Aethlon/Aleph

⭐ 3 · Rust · MIT · 推送 2026-12-21 · [GitHub](https://github.com/Aethlon/Aleph) · [官网](https://aleph.aethlon.xyz) · 组织维护

**AI agent 参与同一工作区的桌面编码环境（Tauri v2）**

Aleph 是一个桌面编码环境，AI agent 与用户共享同一终端、文件树、git 仓库与运行中的程序。采用 Tauri v2（Rust 后端 + React 前端），agent 循环由 Rust 进程内持有，harness 管理会话、运行、队列、steering、取消、恢复、权限与对话历史。提供 PTY 真实终端、tree-sitter 工作区索引（VANTA）、LSP 代理、git worktree 与检查点、SSH 远程与 haru CLI/无头服务器。当前为 pre-1.0（0.1.0），接口与存储键可能变动，Windows x64 为已测试平台；安装包未签名。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Rust 进程内 agent harness：管理 turn 生命周期、会话、队列、权限与历史
- Provider 无关：OpenAI、Anthropic、Google、DeepSeek 及自定义端点；可配 Whisper 听写实现本地使用
- VANTA tree-sitter 索引器生成符号/AST 数据，喂给 FTS+符号搜索、知识图谱与带来源的 agent 记忆
- haru CLI/TUI 通过 HTTP+SSE 驱动同一 harness，haru-server 覆盖无头 PR/bug/edit 任务

## 适用场景

- 让编码 agent 在本地工作区内直接操作终端、文件与 git
- 通过 worktree 隔离与检查点并行运行多个 agent 任务
- 用 haru CLI 在终端或无头服务器上执行 agent 任务

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L15: Aleph is a desktop coding environment where an AI agent is a **participant in the same
> L20: **Rust owns execution and durable state; the frontend owns presentation.** The agent loop is
> L35: |**Agent Desktop first**|Aleph opens on the **ADE** (Agent Desktop Experience): threads, runs, sub-agent DAGs, supe

## 星数曲线

```mermaid
xychart-beta
    title "Aethlon/Aleph 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `9dbf4a942748` · [字段定义](../../DATASET.md)*
