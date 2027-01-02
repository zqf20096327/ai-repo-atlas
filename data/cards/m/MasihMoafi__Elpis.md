# MasihMoafi/Elpis

⭐ 58 · Rust · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/MasihMoafi/Elpis) · [官网](https://elpis.masihmoafi.com/) · 个人维护

**Linux 上的并行编码 agent 工作区：按文件选上下文并追踪改动来源**

基于 OpenAI Codex 的开源 fork，提供共享同一 Rust 引擎与本地聊天记录的桌面（Electron）与终端两个应用。核心机制：Context Ledger 逐项控制下一请求包含的文件并给出 token 估算；每个 writer agent 分配独立 Git worktree，按 Rust 所有权规则约束写路径；工作流支持顺序/并行/递归/投票编排（Kahn 算法分波调度）；Map 可查看 agent 间消息，Smart Prune 在工具结果进入历史前做可审计压缩。仅支持 Linux x86_64，0.5.5 为 alpha 版，无官方 macOS/Windows 构建。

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

- Context Ledger 逐项选择上下文并显示 token 估算
- 每个 writer agent 拥有独立 Git worktree，写路径互斥
- Map 可追踪 agent 间消息，从工作流卡片回溯到产生改动的对话
- Smart Prune 压缩工具输出并保留原始记录供审计

## 适用场景

- 多 agent 并行修改同一 Git 项目时避免写路径冲突
- 在发送请求前审查模型将看到的上下文内容
- 排查某个工作流步骤失败时查看相关 agent 的消息往来
- 导入既有 Codex 与 Claude Code 会话继续工作

## 场景标签

`多智能体` `编码 Agent` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L16: Elpis is an open-source fork of OpenAI Codex. Its desktop and terminal share one Rust engine and a local chat histo
> L169: Use GPT, Claude, Gemini or OpenRouter through a supported account or key. You can switch models in the same conver

## 星数曲线

```mermaid
xychart-beta
    title "MasihMoafi/Elpis 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-23", "2027-01-01", "2027-01-02"]
    y-axis "stars" 53 --> 57
    line [54, 55, 56, 56]
```

2026-12-03 54 → 2027-01-02 56（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `10cb337dcd96` · [字段定义](../../DATASET.md)*
