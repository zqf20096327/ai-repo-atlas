# Soflutionltd/MemoryPilot

⭐ 20 · Rust · NOASSERTION · 推送 2026-12-19 · [GitHub](https://github.com/Soflutionltd/MemoryPilot) · [官网](https://soflution.com) · 个人维护

**为 AI 编码代理提供本地记忆与笔记的 Rust MCP 服务器**

MemoryPilot 作为单一 Rust 二进制的本地 MCP 服务器，为 Cursor、Claude Code、Codex 等 MCP 客户端提供跨会话的共享本地记忆：混合检索（关键词 + 多语言嵌入 + 重排）可按模糊描述找回过往对话与决策，记录历史修订，并提供独立的笔记本。 compact recall 将回复限制在 8,192 字节；写入与本地搜索不调用 LLM。支持 OS 级认证保护敏感操作、XChaCha20-Poly1305 加密备份与归档恢复。许可为 source-available（非开源），嵌入模型为非商用许可，Apple Silicon 与 Linux 提供二进制，Intel Mac 需从源码构建，无 Windows 版本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一 Rust 二进制，零运行时依赖，覆盖 100+ 语言的混合检索
- 任务跨客户端交接：携带目标、进度、决策与下一步
- OS 认证保护（macOS Touch ID / Windows Hello / Linux polkit）与加密备份恢复
- compact recall 限制回复体积，控制上下文开销

## 适用场景

- 在新会话中继续项目而不必重复背景
- 用模糊描述找回某段过往对话或决策
- 在多个 AI 编码工具间共享同一份项目记忆
- 对记忆的修改、删除做本地审批管控

## 场景标签

`Agent 记忆` `语义搜索` · 领域:Agent 开发

## 证据(README 行号)

> L20: MemoryPilot gives Cursor, Claude Code, Codex and other MCP clients a shared local record of your work. It combines 
> L67:  One-liner install for Cursor, Claude Desktop, VS Code, Windsurf, Claude Code, Codex and ChatGPT. Single Rust binar
> L95: - **License.** MemoryPilot is source-available, not open source: free to use, including at work, but not to fork, m

## 星数曲线

```mermaid
xychart-beta
    title "Soflutionltd/MemoryPilot 星数(近 4 点)"
    x-axis ["2026-11-23", "2026-11-29", "2026-12-05", "2026-12-22"]
    y-axis "stars" 17 --> 21
    line [18, 19, 20, 20]
```

2026-11-23 18 → 2026-12-22 20（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `c4ae32154d8b` · [字段定义](../../DATASET.md)*
