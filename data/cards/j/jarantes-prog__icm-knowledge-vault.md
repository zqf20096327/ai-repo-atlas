# jarantes-prog/icm-knowledge-vault

⭐ 10 · MIT · 推送 2026-06-08 · [GitHub](https://github.com/jarantes-prog/icm-knowledge-vault) · 个人维护

**面向个人学习者的 LLM 维护知识库模板：投入资料即产出带引用的笔记**

一个 Claude Code + Obsidian 起步模板，实现 "folders over agents" 的知识库工作流：用户将 PDF、文章、转录等资料放入 raw/ 目录，指令 agent 生成带引用的来源摘要、创建/更新实体与概念页面，并同步 index.md 与 log.md。检索不走 embedding/RAG，文件夹路径即索引，全部内容为纯 markdown 文件。规则（frontmatter、命名、ingest/query/lint 工作流、引用纪律）集中在 Welcome.md。Obsidian 为可选查看器，任何文本编辑器均可打开。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- ingest 工作流：投放资料后 agent 自动写摘要、建页面、更新索引与日志
- 无 embedding/RAG 的位置寻址记忆，文件夹路径即索引
- 纯 markdown 玻璃盒结构，事实错误可定位到具体文件修改
- 不限于特定主题，法务、生物科技、市场、公司内部知识均可用

## 适用场景

- 持续追踪一个快速变化的领域并沉淀个人知识库
- 让 AI agent 代为完成摘要、交叉引用与归档等笔记事务
- 需要每条事实可溯源到文件与引用的知识管理

## 场景标签

`知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L5: A starter template for a *compounding* knowledge vault that an AI agent (e.g. Claude Code) reads and writes for you.
> L7: Inspired by Jake Van Clief's **Interpretable Context Methodology (ICM)** ("folders over agents") and Andrej Karpathy
> L27: The full rules (frontmatter, naming, ingest/query/lint workflows, citation discipline) live in **`Welcome.md`**.

## 星数曲线

```mermaid
xychart-beta
    title "jarantes-prog/icm-knowledge-vault 星数(近 2 点)"
    x-axis ["2026-12-16", "2026-12-18"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-16 10 → 2026-12-18 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `47391fbc1269` · [字段定义](../../DATASET.md)*
