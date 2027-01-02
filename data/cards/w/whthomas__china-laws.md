# whthomas/china-laws

⭐ 29 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/whthomas/china-laws) · 个人维护 · 中文 README

**为 Agent/RAG 提供每日同步的中国法律法规全文数据集**

从国家法律法规数据库（flk.npc.gov.cn）及发改委、商务部、公安部公开页面每日自动同步的法规全文数据集，共 3.2 万+ 部，覆盖宪法、法律、行政法规、司法解释、地方性法规与部门规章。每个法规一个 Markdown 文件，元数据写入 YAML frontmatter（含时效性状态字段），无需数据库与运行时，可用 grep/find 直接检索。配套 SKILL.md 提供 9 类只读查询配方供 Claude Code/Codex/Cursor 等编码检索类 Agent 使用，也可作为 RAG 语料或 SFT 原始语料；同步脚本仅依赖 Python 标准库。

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

- 32,607 个 Markdown 文件，每日 06:00 自动同步并刷新时效性状态
- 每法规一个 Markdown + YAML frontmatter，含 status/id/url 等结构化字段
- SKILL.md 提供 9 类只读查询配方，供编码检索类 Agent 直接执行
- 同步脚本仅依赖 Python 标准库（≥3.8），脚本与文档 MIT 开源

## 适用场景

- 让 Agent 查找法条、判断现行有效性与回溯引用来源
- 作为法律问答、合规检查系统的 RAG 检索语料
- 离线检索宪法、民法典等常用法律全文与历史版本
- 作为 LLM 微调（SFT）的原始语料

## 场景标签

`编码 Agent` `RAG` `微调` · 领域:编码与开发

## 证据(README 行号)

> L3: 每日从国家法律法规数据库（flk.npc.gov.cn）同步的中国法律法规全文数据集：宪法、法律、行政法规、监察法规、司法解释、地方性法规（31 个省级行政区），另补充国家发展改革委、商务部、公安部部门规章，共 3.2 万+ 部。每
> L37: 4. **Agent-ready**：配套 SKILL.md，9 类只读查询配方可直接执行；也适合作为 RAG 语料或 LLM 微调（SFT）的原始语料。

## 星数曲线

```mermaid
xychart-beta
    title "whthomas/china-laws 星数(近 6 点)"
    x-axis ["2026-12-21", "2026-12-22", "2026-12-25", "2026-12-26", "2027-01-01", "2027-01-02"]
    y-axis "stars" 22 --> 29
    line [23, 24, 25, 26, 28, 28]
```

2026-12-21 23 → 2027-01-02 28（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `d51ef4de2c5f` · [字段定义](../../DATASET.md)*
