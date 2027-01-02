# wiltodelta/genealogy-research-skill

⭐ 3 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/wiltodelta/genealogy-research-skill) · [官网](https://wiltodelta.com/projects/genealogy-research-skill/) · 个人维护 · 中文 README

**面向编码 Agent 的家谱研究技能：证据优先地查证家族史**

安装到 Claude Code、Codex、Cursor 等 AI 编码助手中的 SKILL.md 技能包：用户提供祖先姓名、旧出生记录、GEDCOM 家谱或 DNA 匹配名单，技能驱动助手进行同名者区分、日期与引用校验、本地 DNA 数学计算（Colleau 近交、Cazes implex 等）、GEDCOM 5.5.1/7.0 与 Gramps XML 读写，并生成可离线浏览的 HTML 家族图集，导出前自动隐藏在世亲属。档案校验、备份、图集构建均在本地 Python 运行；MIT 许可，需 Python 3.11+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地确定性校验引擎：同名区分、日期/年龄/证明检查，仅在匹配时写入树
- GEDCOM 5.5.1/7.0 与 Gramps XML 兼容，含来源引用与自动备份
- 本地 DNA 匹配分组与群体遗传学计算，原始 DNA 文件不上传
- 可离线分享的交互式家族图集（SVG 地图、肖像、引用记录）

## 适用场景

- 从家族口述出发建立有档案出处引用的家谱
- 校验从 Ancestry/MyHeritage/FamilySearch/Gramps 导出的既有家谱
- 本地分组 DNA 匹配并对应到家系分支
- 生成隐藏在世亲属信息的可分享家族图集

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L151: - **`SKILL.md`** - progressive-disclosure instructions loaded by AI assistants.
> L29: A plain AI chat readily merges two people who share a name and forgets where a date came from. When an 1892 parish 
> L136: - **Local tools vs. cloud AI chats:** tree validation, DNA calculations, backups, and atlas building run locally o

## 星数曲线

```mermaid
xychart-beta
    title "wiltodelta/genealogy-research-skill 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `05de4c17b98c` · [字段定义](../../DATASET.md)*
