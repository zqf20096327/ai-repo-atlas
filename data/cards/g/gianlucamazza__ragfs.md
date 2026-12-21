# gianlucamazza/ragfs

⭐ 18 · Rust · Apache-2.0 · 推送 2026-12-01 · [GitHub](https://github.com/gianlucamazza/ragfs) · [官网](https://gianlucamazza.github.io/ragfs/) · 个人维护

**给 LLM agent 用的 FUSE 文件系统：结构化文件操作与本地语义检索**

以 FUSE 文件系统形式为 LLM agent 提供文件操作接口：通过挂载点内的 .ops/.safety/.semantic 目录以 JSON 反馈执行创建等结构化操作，带软删除、undo 与审计日志；本地构建嵌入索引（gte-small，384 维，Candle 推理，LanceDB 存储），支持语义查询与向量+全文混合检索。仅支持 Linux，需 Rust 1.91+；初始索引不是文件系统快照，向量检索在索引规模较小时为精确扫描。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 .ragfs/.ops/、.safety/、.semantic/ 目录与 agent 交互，操作返回含 undo_id 的 JSON 结果
- 本地语义检索：gte-small 嵌入 + LanceDB，支持向量与 FTS 混合查询
- 审计日志、软删除与 undo 支持
- 支持 PDF、图片、OOXML/ODT 等多种格式文本抽取，代码按函数/类签名分块

## 适用场景

- 让 agent 以文件操作方式安全地读写与组织文档目录
- 对本地文档库做语义搜索（ragfs query）
- 需要可撤销、可审计的自动化文件操作流水线

## 场景标签

`RAG` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L1: RAGFS — agentic FUSE filesystem for LLM agents
> L12: Agentic FUSE filesystem for LLM agents: structured file ops with JSON feedback, soft-delete and undo, audit logging
> L43: Agents talk to the mount through `.ragfs/.ops/`, `.ragfs/.safety/`, and `.ragfs/.semantic/`. Full walkthrough: Gett

## 星数曲线

```mermaid
xychart-beta
    title "gianlucamazza/ragfs 星数(近 5 点)"
    x-axis ["2026-11-22", "2026-11-26", "2026-11-30", "2026-12-16", "2026-12-21"]
    y-axis "stars" 14 --> 19
    line [15, 16, 17, 18, 18]
```

2026-11-22 15 → 2026-12-21 18（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `7da4ce474e3e` · [字段定义](../../DATASET.md)*
