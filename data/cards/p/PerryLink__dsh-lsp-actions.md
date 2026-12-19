# PerryLink/dsh-lsp-actions

⭐ 45 · TypeScript · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/PerryLink/dsh-lsp-actions) · [官网](https://www.npmjs.com/package/dsh-lsp-actions) · 个人维护 · 中文 README

**给 DeepSeek Harness agent 接入真实语言服务器的 LSP 动作插件**

DeepSeek Harness（DSH）的社区插件，把诊断、格式化、补全、代码动作、符号、签名提示、内联提示与重命名八个 lsp_* 工具接到真实语言服务器（typescript-language-server、gopls、pyright、rust-analyzer 等）上，补齐官方 ctx.lsp seam 仅覆盖导航之外的动作面。默认只注册五个只读工具，写入面需 enableWriteTools 开启且经 fs/write-intent 与沙箱审批；另提供 lsp.actions.* JSON-RPC 编辑器协议与 VS Code 扩展。安装依赖 DSH 的 plugin 机制，服务器命令需在 PATH 上。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 八个 lsp_* 工具由真实语言服务器应答，默认只读、写入面需显式开启
- lsp.actions.* 版本化 JSON-RPC 编辑器协议（v1 已冻结），附纯 UI VS Code 扩展
- 写操作走官方 fs/write-intent waterfall 与沙箱审批，冲突以 LSP_ACTION_CONFLICT 拒绝
- 结果条数、字符数、字节与超时均有上限，插件不发起网络请求

## 适用场景

- 让 DSH 中的 agent 获得诊断、补全与重命名等真实 IDE 反馈
- 让 VS Code 等编辑器经协议消费 LSP 能力而不自实现 LSP
- 只读会话下安全地为 agent 提供代码分析信息

## 场景标签

 · 领域:开发者工具/Agent 基础设施

## 证据(README 行号)

> L9: **让 agent 在真实语言服务器上写代码、改代码——诊断、格式化、补全、代码动作、符号、签名、内联提示与重命名一步到位。**
> L11: 面向 DeepSeek Harness 的 LSP 动作面：官方、`ctx.lsp` seam 负责导航，本插件补齐动作闭环，并附带稳定的编辑器 action 协议（`lsp.actions.*`），让 VS Code 等编辑器直
> L89: - **八个 `lsp_*` 工具，默认只注册只读的五个** —— 诊断、符号、签名提示、内联提示与补全开箱可用；格式化、重命名与代码动作需 `enableWriteTools: true` 才注册。全部由真实语言服务器应答，不是

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-lsp-actions 星数(近 7 点)"
    x-axis ["2026-11-20", "2026-11-22", "2026-11-25", "2026-11-29", "2026-12-03", "2026-12-16", "2026-12-19"]
    y-axis "stars" 40 --> 46
    line [41, 42, 43, 44, 43, 44, 45]
```

2026-11-20 41 → 2026-12-19 45（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `1f0224e1ee12` · [字段定义](../../DATASET.md)*
