# svetlovtech/capsa

⭐ 46 · Go · Apache-2.0 · 推送 2026-12-08 · [GitHub](https://github.com/svetlovtech/capsa) · [官网](https://svetlovtech.github.io/capsa/) · 个人维护

**AI agent 的自托管记忆与知识库：MCP 检索 markdown 知识**

capsa 是面向 AI agent 的记忆与知识库：在自托管的 HelixDB 服务器上存储 OKF 格式的 markdown bundle（带 YAML frontmatter 的类型化概念），通过 MCP 提供读取、带版本检查的写入与检索。检索按词（BM25 类）与按语义（可选本地 embeddings 端点）进行，路径中不调用生成模型——笔记如何归并为知识由 agent 自行决定，capsa 仅记录。单二进制加 Docker Compose 启动，明文存储无加密，支持导出为 markdown。明确不支持 PDF/OCR、SSO 与托管服务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 MCP 提供按词与按语义两种检索（本地 embeddings 端点可选）
- OKF markdown bundle 格式，capsa export 可 1:1 导出，无锁定
- 写入带 expected_version 版本检查、变更审计与 human-reviewed 锁
- 不带生成模型：agent 决定什么成为知识，capsa 只记录决策

## 适用场景

- 让编码 agent 跨会话保存并检索项目决策与约定
- 多个 agent 团队共享任务、技能与变更记录的 markdown 基础库
- 敏感文本不出主机的语料：用本地 embeddings 端点自托管检索
- 以 agent 可编辑、人可确认的方式维护 wiki 式记忆库

## 场景标签

`Agent 记忆` `知识库管理` · 领域:Agent 开发

## 证据(README 行号)

> L45: **capsa** is a memory and knowledge base for AI agents over a HelixDB server you run yourself. It stores OKF (Open 
> L31: Ask the cover question from the example. To save a new decision, ask your assistant to update the guide. Notes live

## 星数曲线

```mermaid
xychart-beta
    title "svetlovtech/capsa 星数(近 5 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 43 --> 47
    line [44, 45, 46, 45, 45]
```

2026-12-04 44 → 2026-12-08 45（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `2f1ade45dce9` · [字段定义](../../DATASET.md)*
