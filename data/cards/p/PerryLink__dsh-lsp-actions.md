# PerryLink/dsh-lsp-actions

⭐ 44 · TypeScript · Apache-2.0 · 推送 2026-11-23 · [GitHub](https://github.com/PerryLink/dsh-lsp-actions) · [官网](https://www.npmjs.com/package/dsh-lsp-actions) · 个人维护 · 中文 README

**为 DeepSeek Harness 补齐 LSP 动作面的 agent 插件**

面向 DeepSeek Harness 的社区插件，把八个语言服务器动作（诊断、格式化、补全、代码动作、符号、签名提示、内联提示、重命名）接入真实语言服务器，供 agent 在写代码时调用；另提供 lsp.actions.* JSON-RPC 编辑器协议，VS Code 扩展可将其作为 IDE 后端。写操作走官方 fs/write-intent 与沙箱审批，默认只读、结果有界、不发起网络请求；默认 servers 为空不激活任何服务器，需配置至少一条语言服务器条目。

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
- 编辑器 action 协议 v1（JSON-RPC，字段与错误码冻结承诺）
- 写操作经 fs/write-intent waterfall 与沙箱审批，只读会话拒绝写入
- 服务器进程按需懒启动，结果条数/字节/超时均有上限

## 适用场景

- 让 agent 在编码循环中获取诊断与快速修复
- 通过编辑器协议把 VS Code 连接到 DSH 会话
- 对受控会话执行带审批的格式化与重命名

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L9: 面向 DeepSeek Harness 的 LSP 动作面：官方、`ctx.lsp` seam 负责导航，本插件补齐动作闭环，并附带稳定的编辑器 action 协议（`lsp.actions.*`），让 VS Code 等编辑器直接
> L40: `dsh-lsp-actions` 把 agent 写代码时最需要的那圈反馈接到真实语言服务器上：诊断、格式化、补全、代码动作、符号、签名提示、内联提示与重命名，全部由你 IDE 正在用的那些服务器（`typescript-lan
> L87: - **八个 `lsp_*` 工具** —— 诊断、格式化、补全、代码动作、符号、签名提示、内联提示与重命名，全部由真实语言服务器应答，不是 mock。

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-lsp-actions 星数(近 11 点)"
    x-axis ["2026-10-29", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-19", "2026-11-22", "2026-11-25", "2026-11-29", "2026-12-01"]
    y-axis "stars" 33 --> 45
    line [34, 35, 37, 34, 38, 39, 41, 42, 43, 44, 44]
```

2026-10-29 34 → 2026-12-01 44（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `897542d7b815` · [字段定义](../../DATASET.md)*
