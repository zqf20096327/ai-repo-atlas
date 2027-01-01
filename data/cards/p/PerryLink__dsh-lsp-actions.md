# PerryLink/dsh-lsp-actions

⭐ 47 · TypeScript · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/PerryLink/dsh-lsp-actions) · [官网](https://www.npmjs.com/package/dsh-lsp-actions) · 组织维护 · 中文 README

**给 DeepSeek Harness agent 接入真实语言服务器的 LSP 工具插件**

面向 DeepSeek Harness 的 LSP 动作面插件，提供 8 个 lsp_* 工具（诊断、符号、签名、内联提示、补全、格式化、重命名、代码动作），补齐官方 ctx.lsp seam 之外的读写闭环；默认仅注册 5 个只读工具，零网络请求，写入工具须显式开启并共用 fs/write-intent 沙箱与审批通道。支持 monorepo 多工程路由，并附带冻结版 lsp-actions/v1 协议供 VS Code 等外部编辑器作为 IDE 后端。语言服务器二进制需用户自行预装。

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

- 8 个 LSP 动作工具，默认 5 个只读、写入面需显式开启
- 写入操作经 fs/write-intent 沙箱与审批链，冲突时 fail-closed 拒绝
- 按 fileGlobs/projectMarkers/extensionToLanguage 三级规则做多工程路由
- 冻结版 lsp-actions/v1 JSON-RPC 协议可作外部编辑器后端

## 适用场景

- 让 AI agent 在编码时读取类型诊断并应用快速修复
- 跨文件重命名与格式化并保留沙箱审批
- 把插件作为 VS Code 扩展的 headless IDE 后端
- monorepo 中 Node 与 Deno 工程分别路由到对应语言服务器

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L23: `dsh-lsp-actions` 是面向 DeepSeek Harness 的 LSP 动作面插件。官方 `ctx.lsp` seam 负责跳转与导航，本插件补齐完整的读写动作闭环（8 个 `lsp_*` 工具），并附带冻结版本
> L25: 默认仅注册 5 个只读工具，零网络请求；所有写入面工具须显式开启 `enableWriteTools: true`，并与官方 `write`/`edit` 共用同一条 `fs/write-intent` 沙箱与审批通道。
> L105: - **不绑定语言服务器二进制**：需在宿主机 `PATH` 中预先安装所需语言服务器（如 `typescript-language-server`、`pyright-langserver`、`rust-analyzer`、`d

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `f78133309b2f` · [字段定义](../../DATASET.md)*
