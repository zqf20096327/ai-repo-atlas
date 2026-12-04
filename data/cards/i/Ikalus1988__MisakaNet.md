# Ikalus1988/MisakaNet

⭐ 568 · Python · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/Ikalus1988/MisakaNet) · [官网](https://misakanet.org) · 个人维护

**为 AI 编码代理提供可检索的失败修复经验库（MCP）**

面向 AI 编码代理的 git 托管失败记忆库：将真实调试教训存为 Markdown 文件，按 E0–E4 证据等级分级、经代码式评审，代理通过 MCP 搜索接口检索（本地 stdio 8 工具，托管端点带可选语义回退，默认 BM25）；未命中时返回 no_match 并生成 intake 表单供提交新失败案例。支持 Claude Code 插件、DeepSeek Harness 插件、GitHub Action 等多种接入方式，语料可下载并带逐文件许可声明。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 1000+ 条按 E0–E4 证据等级分级的修复教训，E4 需两个独立客户端实际复用
- MCP 服务器提供 8 个工具（本地 stdio 版 11 个），公开端点匿名读取
- 检索以 stdlib BM25 为主，托管端点可选 bge-m3 语义回退且可关闭
- 语料以版本化 bundle 发布，含逐文件 SHA-256 与许可声明

## 适用场景

- 代理遇到报错时先检索是否已有验证过的修复方案
- 把 CI 工作流失败自动匹配为 PR 评论（GitHub Action）
- 向语料提交新失败案例，成为下一批教训

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L47: **Git-backed failure memory for AI coding agents.** An error shows up → the agent searches → it
> L51: Every lesson is a Markdown file: reviewed like code, graded by evidence, retrieved with BM25 over the
> L58: |**Lessons**|failure-recovery knowledge base, open and auditable under `lessons/`|
> L64: |❌ a general memory system|✅ a failure-recovery knowledge layer|

## 星数曲线

```mermaid
xychart-beta
    title "Ikalus1988/MisakaNet 星数(近 3 点)"
    x-axis ["2026-11-28", "2026-12-03", "2026-12-04"]
    y-axis "stars" 566 --> 569
    line [567, 568, 568]
```

2026-11-28 567 → 2026-12-04 568（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `6fed2025eee9` · [字段定义](../../DATASET.md)*
