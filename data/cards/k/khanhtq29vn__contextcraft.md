# khanhtq29vn/contextcraft

⭐ 66 · Rust · MIT · 推送 2026-11-26 · [GitHub](https://github.com/khanhtq29vn/contextcraft) · [官网](https://khanhtq29vn.github.io/contextcraft/) · 个人维护

**为 LLM 生成符合 token 预算的代码库上下文的压缩工具**

ContextCraft 将仓库转换为适配 LLM token 预算的代码上下文：以依赖关系与任务相关性（Personalized PageRank、BM25F）对文件排序，在完整源码、AST 大纲、路径四个保真层级间分配预算，而非在任意边界截断文件。Rust 核心负责解析、排序、token 计数与预算分配，通过 Python SDK 与 CLI 暴露；支持 Markdown/XML/JSON 输出、git ignore 规则、排除模式与密钥脱敏。token 计数为精确值，预算过小返回错误。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Personalized PageRank 与 BM25F 查询匹配进行文件排序
- FULL/SKEL/SIGS/TREE 四个保真层级平衡细节与 token 成本
- Rust 精确 token 计数，预算不足时返回错误而非估算
- 密钥脱敏、git ignore 与排除模式控制进入产物的内容

## 适用场景

- 为编码 agent 或 LLM 准备限定 token 预算的仓库上下文
- 聚焦认证等子系统生成针对性的代码上下文产物
- 在 Python 应用中通过 SDK 集成代码库压缩流水线

## 场景标签

`RAG` · 领域:知识与检索

## 证据(README 行号)

> L12: ContextCraft turns a repository into code context that fits an LLM's token
> L17: - 🦀 A Rust core handles parsing, ranking, token counting, and budget allocation. Python bindings expose the pipelin
> L18: - 🔎 Personalized PageRank and BM25F query matching favor relevant files and their dependencies.

## 星数曲线

```mermaid
xychart-beta
    title "khanhtq29vn/contextcraft 星数(近 10 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-27", "2026-11-30"]
    y-axis "stars" 37 --> 68
    line [54, 56, 60, 61, 62, 64, 39, 65, 66, 66]
```

2026-10-28 54 → 2026-11-30 66（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `2be7dffaab24` · [字段定义](../../DATASET.md)*
