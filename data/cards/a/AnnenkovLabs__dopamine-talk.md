# AnnenkovLabs/dopamine-talk

⭐ 17 · Shell · MIT · 推送 2026-12-18 · [GitHub](https://github.com/AnnenkovLabs/dopamine-talk) · [官网](https://dopamine.annenkov.me) · 个人维护

**为 AI 编码 agent 提供沟通/规划/工程风格技能包**

一个由五个纯 Markdown（SKILL.md）组成的 agent 技能包，提供英文与俄文两个原生版本，覆盖对话、规划、工程、README 与 changelog 五种模式，目标是调整编码 agent 的输出风格与行为。技能文件零运行时依赖，配套交互式安装脚本可检测本机已有的 agent 并以 symlink 或复制方式安装。README 通过同一模型同一 diff 的 A/B 输出对照展示效果，并说明其倾向激进估计、可能出现的取舍。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 5 个零依赖纯 Markdown 技能（talk/plan/engineering/readme/changelog）
- 英文与俄文两个原生版本
- 交互式一键安装向导，自动检测本机 agent 后 symlink 或复制
- 声明兼容 20+ agent（交互式 CLI 与插件）

## 适用场景

- 为编码 agent 配置一套统一的沟通与输出风格规则
- 让 agent 生成规划文档、README 和 changelog 时遵循同一套约定
- 英文与俄文双语团队的 agent 提示词管理

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L9:  Works with 20+ agents
> L20: - **Headline metrics:** `5 skills` (Talk, Plan, Engineering, README, Changelog) | `2 editions` (Western EN & Native
> L105: All five skills are plain Markdown (`SKILL.md`) with zero runtime dependencies. Install the pack once and your age

## 星数曲线

```mermaid
xychart-beta
    title "AnnenkovLabs/dopamine-talk 星数(近 7 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-06", "2026-12-19", "2026-12-27"]
    y-axis "stars" 11 --> 18
    line [12, 13, 14, 15, 16, 17, 17]
```

2026-11-28 12 → 2026-12-27 17（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `e46c51d07fd1` · [字段定义](../../DATASET.md)*
