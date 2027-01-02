# elboletaire/family-tree-kit

⭐ 10 · Python · MIT · 推送 2026-10-10 · [GitHub](https://github.com/elboletaire/family-tree-kit) · [官网](https://elboletaire.github.io/family-tree-kit/) · 个人维护

**用 AI coding agent 搭建家谱：每人一条笔记，事实皆有出处**

以代码仓库形式维护家谱：每个成员一条 markdown 笔记（frontmatter 记关系，正文记传记），每份文档一条转录笔记并附扫描件，每次修改进入 git 历史，每条事实引用其来源文档。脚本集负责校验（链接、日期、配偶、循环）并生成网站，含树状浏览、祖先扇形图、时间线、地点地图、文档画廊与变更日志，支持密码保护与隐藏在世成员的公开版本。设计上由 Claude Code/Codex 类 agent 驱动：agent 通过 `.agents/skills` 中的技能流程进行访谈、转录文档、维护一致性并运行校验。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每人/每文档一条 markdown 笔记，事实引用来源文档，变更存于 git 历史
- `.agents/skills` 定义 agent 工作流（start-tree、add-document、family-interview、genealogy-research）
- 生成的网站含扇形图、时间线、OpenStreetMap 地点地图与逐日变更日志
- 发布时执行 leak check，公开版默认隐藏在世成员信息

## 适用场景

- 与家人逐条访谈整理家谱并转录老文档
- 建立带密码的家族内部网站分享家谱
- 公开祖先信息给更大范围的亲属浏览
- 导出 GEDCOM 导入 Gramps、MyHeritage、FamilySearch

## 场景标签

`知识库管理` `科研工具` · 领域:知识与检索

## 证据(README 行号)

> L30: A family tree kept as a code repository: **one markdown note per person** (relations in the frontmatter, biography
> L38: It is meant to be worked on with an AI coding agent (Claude Code, Codex…): the agent interviews you, transcribes th
> L96: - uv (it installs the Python dependencies by itself).

## 星数曲线

```mermaid
xychart-beta
    title "elboletaire/family-tree-kit 星数(近 3 点)"
    x-axis ["2026-10-18", "2026-12-31", "2027-01-02"]
    y-axis "stars" 4 --> 11
    line [5, 10, 10]
```

2026-10-18 5 → 2027-01-02 10（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `4176a26d7362` · [字段定义](../../DATASET.md)*
