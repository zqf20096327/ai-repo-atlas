# camunda/skills

⭐ 29 · Python · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/camunda/skills) · [官网](https://camunda.com) · 组织维护

**Camunda 8 官方 AI 编码技能包：让编码 agent 构建流程方案**

Camunda 官方发布的 Agent Skills 技能包集合，含 14 个技能，覆盖 BPMN/DMN/FEEL 编写、表单 schema、连接器与 job worker 实现、c8ctl 集群管理、流程测试与 BPMN AI agent 构建等。采用 SKILL.md 目录格式的开放标准，可被 Claude Code、GitHub Copilot CLI 及其他兼容 runtime 发现加载；命令执行与凭据由宿主提供。多数技能声明为 portable-with-adapter，live 操作需 c8ctl、Camunda 8.8+ 集群与凭据。标注为 technical preview，接口可能变更。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 14 个技能覆盖 BPMN/DMN/FEEL/表单/连接器/job worker/流程测试
- 遵循 Agent Skills 开放标准，同一包可被多个兼容 runtime 发现
- 提供 portability.json 与 skills-index.json 的兼容性审计机制
- 支持 Claude marketplace/plugin 与 GitHub Copilot CLI 两种安装路径

## 适用场景

- 在 Claude Code 或 Copilot CLI 中用自然语言生成和编辑 BPMN/DMN 文件
- 为 Camunda 8 项目搭建本地 c8run 开发集群并部署流程
- 让 AI agent 按 Camunda 官方文档路径查找资料并编写 FEEL 表达式

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L8: These skills use the Agent Skills open standard. The package format is a skill directory containing `SKILL.md` with 
> L31: The repository follows the Agent Skills specification. The audit baseline is **2026-09-11**, recorded as `specRevis

## 星数曲线

```mermaid
xychart-beta
    title "camunda/skills 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-14", "2026-12-27", "2026-12-31"]
    y-axis "stars" 26 --> 30
    line [27, 28, 29, 29]
```

2026-12-02 27 → 2026-12-31 29（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `bd6fdd67d1ec` · [字段定义](../../DATASET.md)*
