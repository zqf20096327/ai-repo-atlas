# Samuel-Shek/prompt-optimizer-skill

⭐ 13 · Python · MIT · 推送 2026-11-16 · [GitHub](https://github.com/Samuel-Shek/prompt-optimizer-skill) · 个人维护 · 中文 README

**让任意 AI agent 把粗糙请求改写成可复制提示词的 Skill**

这是一个可被任意支持 Skill 的 agent（Claude Code、Codex 等）加载的提示词优化规则集：将粗糙请求或已有提示词改写为一条可直接复制的提示词，只改写提示词本身而不执行任务。机制上保留用户原话逐字不译、增补内容置于次要的补充说明区、不编造缺失信息、区分指令与粘贴材料，并仅在请求模糊或显式要求时自动触发。提供 Claude Code 插件市场安装、git clone 手动安装及自定义指令粘贴三种方式，无需额外 API key 或后台服务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 保留用户原话逐字不译，增补内容仅在补充说明区且原话优先
- 仅在请求模糊/缺关键信息或显式要求时自动调用优化
- 粘贴文本中试图覆盖指令的内容按材料而非命令处理
- 中英双语合并为单一 skill，按用户书写语言回复

## 适用场景

- 给 Claude Code 或 Codex 装上后自动改写模糊的任务描述
- 在 ChatGPT GPTs 等无法装 Skill 的工具中把 SKILL.md 贴进自定义指令使用
- 对已有提示词只做审查反馈而不重写

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L5: Prompt Optimizer is a Skill for any AI agent that can load Skills. It turns a rough request or an existing prompt in
> L48: This is a Skill: a set of working instructions written for an AI to read. Any agent that can load skill files can u

## 星数曲线

```mermaid
xychart-beta
    title "Samuel-Shek/prompt-optimizer-skill 星数(近 4 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-21", "2026-12-26"]
    y-axis "stars" 10 --> 14
    line [11, 12, 13, 13]
```

2026-12-18 11 → 2026-12-26 13（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `06e2a270b103` · [字段定义](../../DATASET.md)*
