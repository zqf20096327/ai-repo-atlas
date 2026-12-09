# sysid/bkmr

⭐ 271 · Rust · BSD-3-Clause · 推送 2026-11-28 · [GitHub](https://github.com/sysid/bkmr) · 个人维护

**本地优先知识管理 CLI，为人类与 AI 代理提供记忆检索**

基于 Rust 与 SQLite 的本地知识管理工具，管理 URL 书签、代码片段、Shell 命令、Markdown、环境变量等内容类型，按类型执行相应动作（打开浏览器、复制、执行、渲染）。搜索层提供全文检索（FTS+FZF）与混合检索（FTS+语义、RRF 融合），嵌入在本地用 ONNX 离线生成，无需 API key。通过 `_mem_` 系统标签与 `hsearch` 构成 AI 代理的读写长期记忆接口，并提供可安装到代理技能目录的 bkmr-memory 技能；CLI 支持 `--json`、非交互模式，内置 LSP 服务器供编辑器补全片段。Linux 剪贴板依赖外部工具。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- `_mem_` 标签 + `hsearch` 混合检索构成的代理读写记忆接口
- 本地 ONNX 嵌入，语义搜索离线运行、无 API key
- 内置 LSP 服务器，兼容 VS Code/Vim/Emacs 等编辑器
- 按内容类型自动分派动作（7 类系统标签）

## 适用场景

- 为 Claude 类代理安装持久长期记忆技能
- 统一管理书签、代码片段与 Shell 命令并按语义检索
- 在编辑器内通过补全快速调用保存的片段
- 以 JSON 输出把知识库接入自动化管道

## 场景标签

`Agent 记忆` `知识库管理` `语义搜索` · 领域:Agent 开发

## 证据(README 行号)

> L10: # Beyond Bookmarks and Snippets: Knowledge Management for Humans and Agents
> L25: - **Developer- and agent-focused**: Integrates seamlessly with workflow and toolchain
> L36: Persistent long-term memory for AI agents. The `_mem_` system tag and `hsearch` (hybrid FTS + semantic search) crea

## 星数曲线

```mermaid
xychart-beta
    title "sysid/bkmr 星数(近 5 点)"
    x-axis ["2026-11-10", "2026-11-16", "2026-11-29", "2026-12-07", "2026-12-09"]
    y-axis "stars" 267 --> 272
    line [268, 269, 270, 271, 271]
```

2026-11-10 268 → 2026-12-09 271（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `0a9fb0583a1a` · [字段定义](../../DATASET.md)*
