# PerryLink/dsh-lsp-actions

⭐ 44 · TypeScript · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/PerryLink/dsh-lsp-actions) · [官网](https://www.npmjs.com/package/dsh-lsp-actions) · 个人维护 · 中文 README

**为 DeepSeek Harness agent 提供 LSP 诊断/格式化/补全等 8 个代码动作工具**

面向 DeepSeek Harness 的社区 LSP 动作面插件（与 DeepSeek 官方无关），默认注册 5 个只读工具（诊断、符号、签名、内联提示、补全），开启 enableWriteTools 后增加格式化、重命名与代码动作 3 个写入工具。写入操作经由官方 fs/write-intent 沙箱与审批通道，读后变更或越界以 LSP_ACTION_CONFLICT 拒绝。不绑定语言服务器二进制，需在 PATH 预装如 typescript-language-server、rust-analyzer 等。默认 servers 为空表时工具会以 LSP_ACTION_UNAVAILABLE 失败而非静默。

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

- 8 个 lsp_* 工具覆盖诊断、补全、格式化、重命名等 LSP 动作
- 默认零网络请求（network:none），只读工具开箱注册
- 写入面工具与官方 write/edit 共用 fs/write-intent 沙箱与审批链
- 冻结版 lsp-actions/v1 JSON-RPC 协议可作外部编辑器的 IDE 后端

## 适用场景

- 让 coding agent 在会话中读取 TypeScript/Rust 等项目的类型诊断
- 让 agent 调用语言服务器做跨文件重命名与快速修复
- monorepo 中按 projectMarkers 路由不同语言服务器
- 作为 VS Code 扩展的 headless IDE 后端

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L19: `dsh-lsp-actions` 是面向 DeepSeek Harness 的 LSP 动作面插件。官方 `ctx.lsp` seam 负责跳转与导航，本插件补齐完整的读写动作闭环（8 个 `lsp_*` 工具），并附带冻结版本
> L50: - **8 个完整 LSP 动作工具**：默认注册 5 个只读工具（`lsp_diagnostics`、`lsp_symbols`、`lsp_signature`、`lsp_inlay_hints`、`lsp_completion
> L97: - **不绑定语言服务器二进制**：需在宿主机 `PATH` 中预先安装所需语言服务器（如 `typescript-language-server`、`pyright-langserver`、`rust-analyzer`、`de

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `2f9c5b746ce5` · [字段定义](../../DATASET.md)*
