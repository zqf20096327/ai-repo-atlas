# PerryLink/dsh-lsp-actions

⭐ 43 · TypeScript · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/PerryLink/dsh-lsp-actions) · [官网](https://www.npmjs.com/package/dsh-lsp-actions) · 个人维护 · 中文 README

**为 DeepSeek Harness 补齐 LSP 动作面的 agent 插件**

面向 DeepSeek Harness 的社区插件，将诊断、格式化、补全、代码动作、符号、签名提示、内联提示与重命名八个动作接到真实语言服务器（typescript-language-server、gopls、pyright、rust-analyzer 等），供 agent 编码时调用；同时提供稳定的编辑器 action 协议（lsp.actions.*，JSON-RPC），让 VS Code 等编辑器无需实现 LSP 即可消费这些能力。动作优先走官方 ctx.lsp seam，缺席时回落到内置 stdio 客户端；默认只注册五个只读工具，写盘工具需 enableWriteTools 开启并经官方 fs/write-intent 与沙箱审批。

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

- 八个 lsp_* 工具由真实语言服务器应答，默认只注册五个只读工具
- 编辑器 action 协议 v1 已冻结版本，向后兼容只做加法演进
- 写操作经官方 fs/write-intent waterfall 与沙箱审批，只读会话直接拒绝
- 结果条数、字符数、字节数与超时均有上限，插件不发起网络请求

## 适用场景

- 让 agent 在编码流程中获取诊断并执行格式化、重命名
- VS Code 编辑器通过 lsp.actions.* 协议直接消费语言服务器能力
- 多语言工作区按工程配置文件自动路由到对应语言服务器

## 场景标签

 · 领域:开发者工具/AI 编码基础设施

## 证据(README 行号)

> L7: **让 agent 在真实语言服务器上写代码、改代码——诊断、格式化、补全、代码动作、符号、签名、内联提示与重命名一步到位。**
> L9: 面向 DeepSeek Harness 的 LSP 动作面：官方、`ctx.lsp` seam 负责导航，本插件补齐动作闭环，并附带稳定的编辑器 action 协议（`lsp.actions.*`），让 VS Code 等编辑器直接
> L40: `dsh-lsp-actions` 把 agent 写代码时最需要的那圈反馈接到真实语言服务器上：诊断、格式化、补全、代码动作、符号、签名提示、内联提示与重命名，全部由你 IDE 正在用的那些服务器（`typescript-lan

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `43fcc81a00bc` · [字段定义](../../DATASET.md)*
