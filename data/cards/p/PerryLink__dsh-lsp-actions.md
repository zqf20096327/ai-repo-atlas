# PerryLink/dsh-lsp-actions

⭐ 44 · TypeScript · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/PerryLink/dsh-lsp-actions) · [官网](https://www.npmjs.com/package/dsh-lsp-actions) · 个人维护 · 中文 README

**为 DeepSeek Harness 提供 8 个 LSP 工具的 agent 插件**

dsh-lsp-actions 是 DeepSeek Harness 的社区插件（自称与 DeepSeek 官方无关），在官方 ctx.lsp 跳转/导航能力之外补齐读写动作闭环：诊断、符号、签名提示、内联提示、补全 5 个只读工具默认注册，格式化、重命名、代码动作 3 个写入工具需显式开启并走 fs/write-intent 沙箱与审批通道。插件不发起网络请求，自带冲突预检与 fail-closed 审批逻辑，并附带冻结版 lsp-actions/v1 JSON-RPC 协议供 VS Code 等外部编辑器作为 IDE 后端调用。依赖宿主机 PATH 中预装的语言服务器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 8 个 lsp_* 工具，默认仅注册 5 个只读工具，零网络请求
- 写入工具经 fs/write-intent 沙箱与 approveEscalation 审批链，无应答时 fail-closed
- fileGlobs→projectMarkers→extensionToLanguage 三级规则做多工程/monorepo 路由
- 冻结版 lsp-actions/v1 JSON-RPC stdio 协议，附 examples/vscode 纯 UI 扩展

## 适用场景

- 让 agent 在改代码前读取诊断、应用快速修复与重命名
- 将 headless 语言服务器能力作为 VS Code 扩展的后端
- 在 monorepo 中按工程标记将文件分发到不同语言服务器

## 场景标签

 · 领域:开发者工具/agent 插件

## 证据(README 行号)

> L19: `dsh-lsp-actions` 是面向 DeepSeek Harness 的 LSP 动作面插件。官方 `ctx.lsp` seam 负责跳转与导航，本插件补齐完整的读写动作闭环（8 个 `lsp_*` 工具），并附带冻结版本
> L50: - **8 个完整 LSP 动作工具**：默认注册 5 个只读工具（`lsp_diagnostics`、`lsp_symbols`、`lsp_signature`、`lsp_inlay_hints`、`lsp_completion
> L97: - **不绑定语言服务器二进制**：需在宿主机 `PATH` 中预先安装所需语言服务器（如 `typescript-language-server`、`pyright-langserver`、`rust-analyzer`、`de

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-lsp-actions 星数(近 8 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-29", "2026-12-03", "2026-12-16", "2026-12-19", "2026-12-21", "2026-12-23"]
    y-axis "stars" 41 --> 46
    line [42, 43, 44, 43, 44, 45, 44, 44]
```

2026-11-24 42 → 2026-12-23 44（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `6a5c048ca0c3` · [字段定义](../../DATASET.md)*
