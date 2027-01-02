# sampsn/pair.nvim

⭐ 10 · Lua · MIT · 推送 2026-10-05 · [GitHub](https://github.com/sampsn/pair.nvim) · 个人维护

**Neovim 插件：与 AI agent 共同编辑代码并保持手动掌控**

在 Neovim 内嵌入 agent 会话的配对编程插件：聊天、选区提问、选区修改、光标处插入等操作共享同一个 agent 会话；修改以提案形式写入未保存缓冲区，用户可通过 Accept/Reject/Diff 检查或拒绝。支持多后端（Codex 默认，另有 Antigravity、Copilot CLI、OpenCode 及实验性 API 直连），可切换 agent 与模型并记忆选择。要求 Neovim 0.11+ 与已登录的 agent CLI 或 API key，v0.1.1 为 alpha 版，部分后端仍待实测。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 提案写入未保存缓冲区，经 Accept/Reject/Diff 审阅后生效
- 多后端架构：Codex/Antigravity/Copilot CLI/OpenCode 等，可切换 agent 与模型
- Antigravity 后端支持沙箱内运行命令与可写输出目录授权
- 默认发送当前缓冲区（含未保存修改），可预览与切换完整缓冲区附件

## 适用场景

- 在 Neovim 中与 agent 结对，同时保持对代码写入位置的控制
- 对选中的代码片段提问或请求定向修改
- 让 agent 在沙箱中运行测试与构建，源码其余部分保持只读

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: Code with an AI agent while staying hands-on in Neovim.
> L5: Chat about your project, ask about selected code, or request a change exactly where you want it. Chat and editor act

## 星数曲线

```mermaid
xychart-beta
    title "sampsn/pair.nvim 星数(近 4 点)"
    x-axis ["2026-10-18", "2026-10-22", "2027-01-01", "2027-01-02"]
    y-axis "stars" 7 --> 11
    line [8, 9, 10, 10]
```

2026-10-18 8 → 2027-01-02 10（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `6d7e1b2bbb95` · [字段定义](../../DATASET.md)*
