# PerryLink/dsh-lsp-actions

⭐ 43 · TypeScript · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/PerryLink/dsh-lsp-actions) · [官网](https://www.npmjs.com/package/dsh-lsp-actions) · 个人维护 · 中文 README

**为 DeepSeek Harness 提供 LSP 动作工具面的社区插件**

以 DSH 插件形式挂载（id: lsp-actions），把诊断、格式化、补全、代码动作、符号、签名、内联提示与重命名八类操作接到真实语言服务器（如 typescript-language-server、gopls、pyright、rust-analyzer）上。动作优先走官方 ctx.lsp seam，缺席时回落到插件内置 stdio 客户端。附带 JSON-RPC 编辑器 action 协议（lsp.actions.*）供 VS Code 等编辑器消费。六个工具只读，格式化与重命名经官方 fs/write-intent 与沙箱审批写盘。默认 servers 为空时不激活任何服务器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 八个 lsp_* 工具由真实语言服务器应答，六个只读、两个写盘
- 稳定编辑器 action 协议 v1（JSON-RPC），带冻结版本与稳定错误码
- 写操作走官方 fs/write-intent waterfall 与沙箱审批，read-only 会话拒绝写入
- 结果条数、字符数、字节与超时均有上限；不发起任何网络请求

## 适用场景

- 让 agent 在写代码时获得诊断、补全、快速修复等语言服务器反馈
- 让 VS Code 等编辑器通过 JSON-RPC 直接消费 LSP 动作能力
- 在只读沙箱会话中安全地查询符号、签名与内联提示

## 场景标签

 · 领域:开发工具/Agent 工具链

## 证据(README 行号)

> L9: 面向 DeepSeek Harness 的 LSP 动作面：官方、`ctx.lsp` seam 负责导航，本插件补齐动作闭环，并附带稳定的编辑器 action 协议（`lsp.actions.*`），让 VS Code 等编辑器直接
> L40: `dsh-lsp-actions` 把 agent 写代码时最需要的那圈反馈接到真实语言服务器上：诊断、格式化、补全、代码动作、符号、签名提示、内联提示与重命名，全部由你 IDE 正在用的那些服务器（`typescript-lan
> L87: - **八个 `lsp_*` 工具** —— 诊断、格式化、补全、代码动作、符号、签名提示、内联提示与重命名，全部由真实语言服务器应答，不是 mock。

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-lsp-actions 星数(近 9 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-19", "2026-11-22", "2026-11-25", "2026-11-29", "2026-12-03", "2026-12-07"]
    y-axis "stars" 33 --> 45
    line [34, 38, 39, 41, 42, 43, 44, 43, 43]
```

2026-11-07 34 → 2026-12-07 43（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `248804eb06ba` · [字段定义](../../DATASET.md)*
