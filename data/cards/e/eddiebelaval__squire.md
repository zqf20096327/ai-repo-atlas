# eddiebelaval/squire

⭐ 21 · Python · MIT · 推送 2026-12-08 · [GitHub](https://github.com/eddiebelaval/squire) · [官网](https://id8labs.app) · 个人维护

**给 Claude Code 用户的规则、命令、技能与流程工具包**

一组文件形式的配置与模板集合：包含行为规则文件（放入项目根目录或 ~/.claude/CLAUDE.md 即被 Claude Code 读取）、82 个斜杠命令、356 个技能、36 个自定义 agent、11 阶段门禁流水线、Director/Builder 双模型编排模式与 6 个思考框架模板。安装方式为 curl 复制单文件、git clone 后运行 install.sh，或按需挑选单个文件。定位为使 AI 编码 agent 行为更规范的规则与流程集，而非独立产品。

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

- 82 个 Claude Code 斜杠命令与 356 个领域技能
- 11 阶段 stage-gate 构建流水线与门禁问题
- Director/Builder 双模型编排模式与失败阈值机制
- VISION/SPEC/BUILDING 三文档同步与漂移检测

## 适用场景

- 为 Claude Code 项目配置统一的行为规则与工作流命令
- 用阶段门禁流水线管理 AI 辅助开发从概念到上线的过程
- 用双模型编排分工规划与编码任务
- 维护团队产品文档与实现状态的一致性

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L9: Squire is a collection of rules, patterns, templates, and tools that make AI coding agents (Claude Code, Cursor, Cop
> L11: It's not a product. It's an operating system -- a set of files you drop into your project or your global config tha
> L17: |`squire.md`|1|The flagship. A complete behavioral ruleset for AI agents -- drop it into your project root or `~/.c

## 星数曲线

```mermaid
xychart-beta
    title "eddiebelaval/squire 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 20 --> 22
    line [21, 21]
```

2026-11-26 21 → 2026-12-25 21（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `71832e9b136a` · [字段定义](../../DATASET.md)*
