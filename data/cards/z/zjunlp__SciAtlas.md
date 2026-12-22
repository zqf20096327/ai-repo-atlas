# zjunlp/SciAtlas

⭐ 181 · Python · MIT · 推送 2026-12-13 · [GitHub](https://github.com/zjunlp/SciAtlas) · [官网](http://sciatlas.openkg.cn/) · 组织维护 · 中文 README

**科研人员的文献知识图谱 CLI：文献检索与科研工作流自动化**

基于托管 SciAtlas 科学知识图谱 API 的 pip 客户端与 CLI，无需自建 Neo4j 或维护图数据。图谱连接论文、作者、机构、期刊、关键词与四级研究分类。提供图感知论文搜索、文献综述、idea 生成/评估/落地、趋势分析、作者画像等 12 类任务，输出可复现的 JSON 工件与 Markdown 报告；支持将检索与工作流打包为 Agent Skill 供 Codex、Claude Code 等编程 agent 使用。需注册 API token，LLM 关键词提取为可选配置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 12 类 CLI 任务：论文搜索、文献综述、idea 生成/评估、趋势分析等
- 图感知搜索：关键词、语义匹配、标题锚点、引用与图传播结合
- 输出 request.json/response.json 等 machine-readable 工件与报告
- agent-skill/ 包可将工作流迁移到 Codex、Claude Code 等 agent

## 适用场景

- 给定研究主题自动完成文献综述与证据收集
- 评估或生成研究 idea 并获取差异化证据
- 分析某领域趋势或研究者学术轨迹

## 场景标签

`知识图谱` `RAG` `科研工具` · 领域:知识与检索

## 证据(README 行号)

> L7:  A pip-installable client and CLI for literature-grounded scientific research workflows on top of the hosted SciAtla
> L53: - **research workflow automation**: run literature review, idea grounding, idea evaluation, idea generation, trend 
> L56: - **portable Agent Skill pack**: use `agent-skill/` to migrate SciAtlas retrieval and the current literature-review

## 星数曲线

```mermaid
xychart-beta
    title "zjunlp/SciAtlas 星数(近 8 点)"
    x-axis ["2026-11-23", "2026-11-28", "2026-11-30", "2026-12-09", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-22"]
    y-axis "stars" 173 --> 182
    line [174, 175, 176, 177, 179, 180, 181, 181]
```

2026-11-23 174 → 2026-12-22 181（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `3616f2413716` · [字段定义](../../DATASET.md)*
