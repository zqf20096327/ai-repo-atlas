# PerryLink/dsh-lsp-actions

⭐ 45 · TypeScript · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/PerryLink/dsh-lsp-actions) · [官网](https://www.npmjs.com/package/dsh-lsp-actions) · 个人维护 · 中文 README

**为 DeepSeek Harness agent 接入真实语言服务器的 LSP 动作插件**

面向 DeepSeek Harness 的社区插件（与官方无关），把诊断、格式化、补全、代码动作、符号、签名提示、内联提示与重命名八类 LSP 动作暴露为 `lsp_*` 工具，由 typescript-language-server、gopls、pyright 等真实语言服务器应答。默认只注册五个只读工具，写操作需 `enableWriteTools` 且走官方 `fs/write-intent` 与沙箱审批；同时提供 `lsp.actions.*` JSON-RPC 编辑器协议供 VS Code 等编辑器消费。默认 `servers: {}` 不激活任何服务器，需自行配置语言服务器条目。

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

- 八个 lsp_* 工具，默认只读五个，写入面需显式开启
- 写操作经官方 fs/write-intent waterfall 与沙箱审批，read-only 会话直接拒绝
- 编辑器 action 协议 v1（JSON-RPC，版本冻结），附 VS Code 扩展
- 结果条数/字符数/字节/超时均有上限，不发起网络请求

## 适用场景

- 让 agent 在写代码时拿到真实诊断与快速修复
- 给 VS Code 配一个不自实现 LSP 的 IDE 后端
- 在只读沙箱会话中安全使用格式化与重命名

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L11: 面向 DeepSeek Harness 的 LSP 动作面：官方、`ctx.lsp` seam 负责导航，本插件补齐动作闭环，并附带稳定的编辑器 action 协议（`lsp.actions.*`），让 VS Code 等编辑器直
> L42: `dsh-lsp-actions` 把 agent 写代码时最需要的那圈反馈接到真实语言服务器上：诊断、格式化、补全、代码动作、符号、签名提示、内联提示与重命名，全部由你 IDE 正在用的那些服务器（`typescript-lan
> L89: - **八个 `lsp_*` 工具，默认只注册只读的五个** —— 诊断、符号、签名提示、内联提示与补全开箱可用；格式化、重命名与代码动作需 `enableWriteTools: true` 才注册。全部由真实语言服务器应答，不是

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-lsp-actions 星数(近 8 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-25", "2026-11-29", "2026-12-03", "2026-12-16", "2026-12-19", "2026-12-20"]
    y-axis "stars" 40 --> 46
    line [41, 42, 43, 44, 43, 44, 45, 45]
```

2026-11-21 41 → 2026-12-20 45（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `a00859a96399` · [字段定义](../../DATASET.md)*
