# sysid/bkmr

⭐ 274 · Rust · BSD-3-Clause · 推送 2026-12-20 · [GitHub](https://github.com/sysid/bkmr) · 个人维护

**面向人类与 AI agent 的本地知识管理 CLI：存任意内容并按语义检索**

Rust 编写的本地知识管理工具，存储 URL、代码片段、Shell 命令、Markdown、环境变量与本地文件，按内容类型自动分派动作（打开/复制/执行/渲染）。检索支持全文（FTS）、模糊（FZF）与混合语义搜索（RRF 融合，本地 ONNX 嵌入离线运行，无需 API key）。提供 `_mem_` 系统标签与 hsearch 构成的 agent 记忆读写接口，并可安装 bkmr-memory 技能到 agent skills 目录。内置 LSP 服务器供编辑器补全片段。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 混合搜索：FTS + 语义（本地 ONNX 嵌入，离线无 API key），命中带相似度分数
- _mem_ 标签 + hsearch 提供 agent 长期记忆读写接口，附 bkmr-memory 技能安装
- 内容类型感知动作分派（URL/片段/脚本/Markdown/环境变量），JSON 输出与非交互模式面向自动化
- 内置 LSP 服务器，兼容 VS Code/Vim/Emacs 及 JetBrains 插件

## 适用场景

- 作为 agent 的持久长期记忆：写入事实并用语义搜索取回
- 统一管理书签、代码片段、常用命令与 Markdown 笔记
- 在编辑器中通过 LSP 补全直接插入片段
- 本地离线环境下做全文与语义检索（隐私优先）

## 场景标签

`Agent 记忆` `知识库管理` `语义搜索` · 领域:Agent 开发

## 证据(README 行号)

> L10: # Beyond Bookmarks and Snippets: Knowledge Management for Humans and Agents
> L29: - **Privacy-focused**: Fully local — database, embeddings, and search all run offline
> L118: |`hsearch`|Hybrid search: FTS + semantic with RRF fusion; `--mode exact`: keywords only; `--mode semantic`: meanin

## 星数曲线

```mermaid
xychart-beta
    title "sysid/bkmr 星数(近 7 点)"
    x-axis ["2026-11-23", "2026-11-29", "2026-12-07", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-22"]
    y-axis "stars" 268 --> 275
    line [269, 270, 271, 272, 273, 274, 274]
```

2026-11-23 269 → 2026-12-22 274（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `a23b1aa32a99` · [字段定义](../../DATASET.md)*
