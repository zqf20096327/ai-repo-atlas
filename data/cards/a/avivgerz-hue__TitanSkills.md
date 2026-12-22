# avivgerz-hue/TitanSkills

⭐ 5 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/avivgerz-hue/TitanSkills) · [官网](https://avivgerz-hue.github.io/TitanSkills/) · 个人维护

**面向各类 AI agent 的开源 Agent Skills 技能包**

独立的开源 Agent Skills 技能包，为读取 Agent Skills 格式的 agent（Grok Build、Grok Bot、Claude Code、Cursor 等）提供九个技能：任务路由、设计、工程、验证、研究、产品、上下文效率、项目记忆与工作流，由 Markdown 文件加本地 Python 工具构成。安装器支持预览（不加 --apply 不写入）、按 manifest 卸载；提供五种分发格式，适配 .agents/.claude/.cursor/.grok 等技能目录。声明不改变模型本身；当前为技术预览版（0.12.1-preview.1，未签名），无沙箱，无遥测与网络调用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 九个技能覆盖设计、工程、验证、研究、产品、上下文与工作流
- 确定性本地工具路由/对比度检查/上下文规划，无需模型参与
- 安装器先预览后写入，uninstall 仅移除安装器添加的文件
- 仅用 Python 标准库，支持 Python 3.11–3.13

## 适用场景

- 给支持 Agent Skills 格式的编码 agent 安装任务路由与验证流程
- 用本地脚本在无模型情况下做对比度检查和上下文成本估算
- 审查任意 Agent Skills 仓库的上下文开销与引用完整性

## 场景标签

`编码 Agent` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L9: TitanSkills is an independent, open-source skill pack for AI agents: **Grok Build**, **Grok Bot** and any other agen
> L81: TitanSkills uses the standard Agent Skills format, so it installs wherever an agent reads skill folders: `.agents/s

## 星数曲线

```mermaid
xychart-beta
    title "avivgerz-hue/TitanSkills 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-22"]
    y-axis "stars" 4 --> 6
    line [5, 5]
```

2026-12-21 5 → 2026-12-22 5（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `7932d48b2edc` · [字段定义](../../DATASET.md)*
