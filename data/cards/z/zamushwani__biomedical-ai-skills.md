# zamushwani/biomedical-ai-skills

⭐ 10 · Jupyter Notebook · MIT · 推送 2026-09-19 · [GitHub](https://github.com/zamushwani/biomedical-ai-skills) · 个人维护

**给生物医学研究者的 AI agent 技能文件集，覆盖癌症多组学分析**

一组 SKILL.md 格式的领域知识文件：AI 编码 agent 在生成代码前读取，按已验证的协议处理 TCGA/GEO 数据、统计与生信分析。覆盖 18 个技能，包括多组学分析、免疫浸润、生存分析、单细胞、空间转录组、变异注释、临床 NLP 等，每个技能附验证套件与已执行教程 notebook。提供 PyPI 包按需安装到 .claude/skills 等目录，另含 10 个 Claude Code 斜杠命令；文件为纯 Markdown，跨平台入口文件由脚本校验一致性。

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

- 18 个癌症生物信息学技能（多组学/单细胞/空间转录组/变异注释等）
- 每个技能带验证套件，run_benchmarks.py 统一执行并区分失败与无法运行
- 纯 Markdown 无 agent 专属语法，AGENTS.md 为单一事实源并提供跨平台一致性检查
- 10 个 Claude Code 斜杠命令， pitfalls 内联随提示传递

## 适用场景

- 让 Claude Code/Cursor 按正确参数处理 TCGA 表达、突变、CNV 数据
- 搭单细胞或空间转录组分析流程时避免默认参数陷阱
- 通过斜杠命令快速完成 DEG、GSEA、生存分析等任务
- 为生物医学数据库构建给 agent 用的 MCP 服务器

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L3: SKILL.md files for cancer bioinformatics. Drop one into your project and your AI coding agent handles TCGA data, nor
> L138: A file that gives AI coding agents domain knowledge for a specific field. The agent reads it before generating cod

## 星数曲线

```mermaid
xychart-beta
    title "zamushwani/biomedical-ai-skills 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-01"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-31 10 → 2027-01-01 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `9f8aa50ca5f5` · [字段定义](../../DATASET.md)*
