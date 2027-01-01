# PerryLink/dsh-lsp-actions

⭐ 47 · TypeScript · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/PerryLink/dsh-lsp-actions) · [官网](https://www.npmjs.com/package/dsh-lsp-actions) · 个人维护 · 中文 README

**为 DeepSeek Harness 补齐 LSP 动作面的插件：诊断/格式化/重命名等 8 工具**

DeepSeek Harness（DSH）的社区插件，在不与官方 ctx.lsp 接缝冲突的前提下补齐语言服务器动作闭环：默认注册 5 个并发安全只读工具（诊断、符号、签名提示、内联提示、补全），3 个写入工具（格式化、重命名、代码动作）须显式开启并经 fs/write-intent 沙箱与 approveEscalation 审批。按 fileGlobs→projectMarkers→extensionToLanguage 确定性路由多语言服务器，优先复用官方接缝，缺失时回退本地 stdio 语言服务器；另提供 lsp-actions/v1 JSON-RPC 编辑器协议可作外部编辑器后端。要求 DSH >=0.3.0-rc.4 <0.5.0-0 与 Node ^24.22.3 || >=26.13.1。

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

- 8 个读写 LSP 工具：默认只读 5 个并发安全，写入 3 个需显式开启并走审批链
- fileGlobs→projectMarkers→extensionToLanguage 确定性多项目路由，优先官方 ctx.lsp、自动回退本地 stdio 服务器
- 冻结版 lsp-actions/v1 JSON-RPC 编辑器协议，可作外部编辑器后端
- 零默认网络请求与零副作用 PATH/PATHEXT 探测

## 适用场景

- 让 AI Agent 在真实代码库中获得实时诊断、符号大纲与补全能力
- 在受控审批下让 Agent 执行格式化、跨文件重命名与代码修复
- 将 LSP 动作面通过 JSON-RPC 协议接入外部编辑器

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: **面向 DeepSeek Harness 的完整 LSP 动作面插件：8 个读写语言服务器工具、确定性多项目路由、`lsp-actions/v1` 编辑器协议与零副作用 PATH 探测**
> L15: 官方 `ctx.lsp` 接缝覆盖了代码跳转与导航，但 Agent 在真实代码库中改代码时，还需要实时诊断、符号大纲、签名提示、内联类型、补全，以及在受控审批下执行格式化、跨文件重命名与代码修复。`dsh-lsp-actions`
> L17: - **默认只读、写入受控审批**：默认仅注册 5 个并发安全只读工具（`lsp_diagnostics`、`lsp_symbols`、`lsp_signature`、`lsp_inlay_hints`、`lsp_completi

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-lsp-actions 星数(近 8 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-16", "2026-12-19", "2026-12-21", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 42 --> 48
    line [44, 43, 44, 45, 44, 45, 47, 47]
```

2026-12-02 44 → 2027-01-01 47（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `810b7517c5a6` · [字段定义](../../DATASET.md)*
