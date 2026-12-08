# Mola-maker/knowledge_alignment

⭐ 3 · Python · NOASSERTION · 推送 2026-11-27 · [GitHub](https://github.com/Mola-maker/knowledge_alignment) · 个人维护

**面向开发者的 AI 编码知识对齐 agent 技能**

一个 Open Agent Skills 格式的技能包：在 AI 完成代码改动后反向'拷问'开发者，用小学到高中水平的四步教学讲解改动原理，逐题开放式提问直至验证因果理解，并记录知识债务。配套 Python CLI（零必装依赖）提供会话账本、理解度/效率/ROI 指标计算、SVG 证书与多语言技术栈徽章渲染，以及可插拔的 RAG 记忆后端（本地 BM25、Obsidian、ChromaDB、LanceDB、Mem0）。通过 npx skills 安装，适配 Claude Code、Cursor 等多种 harness。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 任务完成后 AI 反向面试开发者，逐问验证因果理解
- 零必装依赖的 Python CLI，本地 BM25 记忆后端
- 可插拔 RAG 后端：Obsidian/ChromaDB/LanceDB/Mem0
- ka attest 生成带 SHA-256 指纹的 SVG 治理证书

## 适用场景

- AI 生成代码后确保团队成员真正理解而非黑箱累积
- 在 PR 治理流程中区分人工签署与 AI 生成痕迹
- 用 Obsidian 或向量库跨会话记忆已掌握的知识点

## 场景标签

`知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L52: `/grill-me` interviews the developer *before* design; **`knowledge-alignment` flips `/grill-me` around**. After the
> L131: Works with **Claude Code, Antigravity, Codex, Cursor, Gemini CLI**, and any Open Agent Skills harness:

## 星数曲线

```mermaid
xychart-beta
    title "Mola-maker/knowledge_alignment 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-08"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-11-30 3 → 2026-12-08 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `9e604ac637a9` · [字段定义](../../DATASET.md)*
