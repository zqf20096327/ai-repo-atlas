# comsky/remy-skill-recipes

⭐ 15 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/comsky/remy-skill-recipes) · [官网](https://skills.sh/comsky/remy-skill-recipes) · 个人维护 · 中文 README

**面向 LLM agent 的软件工程 SKILL.md 结构化工作流配方集**

按 SKILL.md 开放标准组织的可复用提示词工作流集合，覆盖代码审查、PR 审查与合并、提交前清理、多 agent 会话拆分与交接、架构文档生成、竞品与开源对比、CJK 排版诊断等场景。每条技能分 Execution（单次运行）与 System（持久/自动化）两类，规定必需输入、输出格式、守则与失败模式；技能声明模型无关，仅要求具备推理能力的 LLM 与长上下文。通过 skills.sh 市场批量或单个安装，也可手动复制到各 agent 目录。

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

- 技能遵循 SKILL.md 开放标准，兼容多款 agent 工具
- 区分 Execution 与 System 两类技能并规定统一结构（输入/输出/守则/失败模式）
- 多 agent 会话拆分、远程交接与完成归档工作流
- 发现阶段仅读取 name/description（约 100 tokens），激活时才加载全文

## 适用场景

- 让编码 agent 按固定流程审查 PR 并在 CI 通过后合并
- 把未完成任务拆分到多个并行 agent 会话并交接给其他机器
- 生成带风险分级的架构文档并沉淀前端决策记录

## 场景标签

`提示工程` `代码审查` `编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5: This repository is a curated collection of reusable, structured prompt workflows
> L9: Each skill follows the SKILL.md open standard —
> L233: This repository is primarily maintained for personal reuse,

## 星数曲线

```mermaid
xychart-beta
    title "comsky/remy-skill-recipes 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-30", "2026-12-31"]
    y-axis "stars" 12 --> 16
    line [13, 15, 15]
```

2026-12-02 13 → 2026-12-31 15（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `7b0d117f4997` · [字段定义](../../DATASET.md)*
