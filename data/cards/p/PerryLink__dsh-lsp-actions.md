# PerryLink/dsh-lsp-actions

⭐ 45 · TypeScript · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/PerryLink/dsh-lsp-actions) · [官网](https://www.npmjs.com/package/dsh-lsp-actions) · 个人维护 · 中文 README

**给 DeepSeek Harness agent 提供 LSP 读写动作的插件**

面向 DeepSeek Harness 的 LSP 动作面插件，补齐官方 ctx.lsp seam 之外的读写闭环：8 个 lsp_* 工具覆盖诊断、符号、签名、内联提示、补全、格式化、重命名与代码动作；默认仅注册 5 个只读工具且零网络请求，写入工具须显式开启并走 fs/write-intent 沙箱与审批通道。支持 monorepo 多工程路由，并提供冻结版 lsp-actions/v1 JSON-RPC 协议供 VS Code 等外部编辑器作为 IDE 后端。依赖宿主机 PATH 中预装的语言服务器，需 DSH 0.4/0.5 版本区间与 Node >=24.9。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 8 个 LSP 动作工具，默认 5 个只读、写入工具须显式开启
- 写入操作经 fs/write-intent 沙箱与审批链，冲突时以 LSP_ACTION_CONFLICT 拒绝
- fileGlobs→projectMarkers→extensionToLanguage 三级 monorepo 路由
- lsp-actions/v1 冻结协议支持 VS Code 扩展作为 IDE 后端

## 适用场景

- 让 DSH agent 在写代码前读取类型诊断与签名提示
- 通过 agent 触发格式化、重命名与快速修复并保留审批
- 把 VS Code 扩展接到该插件的 headless 后端上

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L19: `dsh-lsp-actions` 是面向 DeepSeek Harness 的 LSP 动作面插件。官方 `ctx.lsp` seam 负责跳转与导航，本插件补齐完整的读写动作闭环（8 个 `lsp_*` 工具），并附带冻结版本
> L50: - **8 个完整 LSP 动作工具**：默认注册 5 个只读工具（`lsp_diagnostics`、`lsp_symbols`、`lsp_signature`、`lsp_inlay_hints`、`lsp_completion

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-lsp-actions 星数(近 7 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-12-03", "2026-12-16", "2026-12-19", "2026-12-21", "2026-12-27"]
    y-axis "stars" 42 --> 46
    line [43, 44, 43, 44, 45, 44, 44]
```

2026-11-28 43 → 2026-12-27 44（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `bdb8058483c1` · [字段定义](../../DATASET.md)*
