# ymguo21/paperglean

⭐ 7 · Python · MIT · 推送 2026-12-13 · [GitHub](https://github.com/ymguo21/paperglean) · 个人维护

**给编码 agent 的每日论文筛选与研究信息流工具**

PaperGlean 每日从用户选定的 arXiv 分类与会议/期刊来源收集新论文，按种子论文与用户评分学习偏好进行排序，抓取全文后生成摘要、Problem/Idea/Contribution 拆解与 1–5 质量分。用户在本地阅读页评分，标记深读后由编码 agent 开启全文对话并归档为 Markdown/Notion 笔记。数据与评分保留在本机，通过对话修改配置，支持插件扩展来源与检索索引。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从 arXiv、会议与期刊收集论文，按用户评分学习排序偏好
- 抓取全文并生成 gist、三段式拆解与质量评分
- 深读对话、归档笔记，可同步到 Notion 工作区
- 论文工具可导出为 MCP server 供其他 agent 使用

## 适用场景

- 每天自动筛选与自己研究方向相关的新论文
- 让编码 agent 深读论文并归档解释与讨论笔记
- 把论文检索工具部署为 MCP 服务给其他 agent

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L103: You operate PaperGlean by talking to your coding agent. It follows the
> L151: PaperGlean's paper commands work locally as soon as it is installed. To give

## 星数曲线

```mermaid
xychart-beta
    title "ymguo21/paperglean 星数(近 5 点)"
    x-axis ["2026-12-02", "2026-12-04", "2026-12-12", "2026-12-24", "2026-12-25"]
    y-axis "stars" 2 --> 8
    line [3, 4, 5, 7, 7]
```

2026-12-02 3 → 2026-12-25 7（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 mid · 依据 README sha `227373db5307` · [字段定义](../../DATASET.md)*
