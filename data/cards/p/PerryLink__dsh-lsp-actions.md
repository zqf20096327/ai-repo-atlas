# PerryLink/dsh-lsp-actions

⭐ 44 · TypeScript · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/PerryLink/dsh-lsp-actions) · [官网](https://www.npmjs.com/package/dsh-lsp-actions) · 个人维护 · 中文 README

**为 DeepSeek Harness 提供 8 个 LSP 读写工具的插件**

面向 DeepSeek Harness 的社区插件，通过 8 个 `lsp_*` 工具为 agent 提供诊断、符号、签名、内联提示、补全等只读能力，以及格式化、重命名、代码动作等写入能力。默认仅注册 5 个只读工具、零网络请求，写入工具需显式开启并经 `fs/write-intent` 沙箱与审批通道；优先复用官方 `ctx.lsp` seam，无 seam 时回退到内置 stdio 客户端。要求宿主机 PATH 中预先安装语言服务器，支持通过 JSON-RPC 协议供 VS Code 等外部编辑器调用。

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

- 8 个 LSP 动作工具：5 只读默认启用，3 写入需显式开启
- 三级规则（fileGlobs→projectMarkers→extensionToLanguage）做 monorepo 多工程路由
- 写入操作经 fs/write-intent 沙箱与审批链，冲突时 fail-closed 拒绝
- 冻结版 lsp-actions/v1 JSON-RPC 协议，可作外部编辑器的 IDE 后端

## 适用场景

- 让 agent 在编码会话中直接读取类型诊断与补全
- agent 执行跨文件重命名与格式化前自动预检冲突
- VS Code 扩展通过 JSON-RPC 调用本插件作为语言服务后端

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L17: `dsh-lsp-actions` 是面向 DeepSeek Harness 的 LSP 动作面插件。官方 `ctx.lsp` seam 负责跳转与导航，本插件补齐完整的读写动作闭环（8 个 `lsp_*` 工具），并附带冻结版本
> L19: 默认仅注册 5 个只读工具，零网络请求；所有写入面工具须显式开启 `enableWriteTools: true`，并与官方 `write`/`edit` 共用同一条 `fs/write-intent` 沙箱与审批通道。
> L49: - **优先复用官方 `ctx.lsp` seam**：通过 `ActionRunner` provider 接口逐次调用解析宿主 `ctx.lsp`，未挂载 seam 时自动回退到内置 stdio 语言服务器客户端。

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-lsp-actions 星数(近 8 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-29", "2026-12-03", "2026-12-16", "2026-12-19", "2026-12-21", "2026-12-22"]
    y-axis "stars" 41 --> 46
    line [42, 43, 44, 43, 44, 45, 44, 44]
```

2026-11-23 42 → 2026-12-22 44（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `297b2b643e67` · [字段定义](../../DATASET.md)*
