# ychampion/ystack

⭐ 25 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/ychampion/ystack) · 个人维护

**为 Claude Code 等编程 agent 提供插件、技能与配置工具集**

ystack 是面向 Claude Code、Codex、OpenCode、Antigravity 与 Devin 等编程 agent 的 mods、skills 与安装配置工具集合，面向长时间运行 coding agent 的开发者。核心机制：43 个 mods 分为用量控制（context-meter、prompt-diet、output-diet、model-router）、行为约束（push-guard、verify、package-bouncer、loop-breaker）与会话管理等组别，通过 Claude Code plugin marketplace 安装，setup 脚本为检测到的每个 agent 部署 60 个技能，并支持后台自动更新与 headless 运行（claude -p、Agent SDK）。声明为早期版本 0.3。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 43 个 mods 与 60 个 skills，通过 Claude Code 插件市场一行命令安装
- 用量控制 mods：context-meter 交接压缩、prompt-diet/output-diet 减少每轮传输
- 守卫 mods：push-guard、verify、package-bouncer、iron-rules 等规则以代码形式强制
- setup 脚本为检测到的全部 agent（含 Codex、Devin）统一部署技能并支持自动更新

## 适用场景

- 为长时间运行的 Claude Code 会话降低用量并保持上下文可控
- 以规则代码约束 agent 的推送、测试与依赖包行为
- 在同一台机器为多个编程 agent（Codex/OpenCode/Devin 等）统一安装守卫与技能

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: ystack is a collection of mods, skills, and setup tools for Claude Code, Codex, OpenCode, Antigravity and Devin. It 
> L25: `ystack-core` is the 14 mods that carry the measured savings and the guards: `ystack-stats`, `ystack-setup`, `conte

## 星数曲线

```mermaid
xychart-beta
    title "ychampion/ystack 星数(近 10 点)"
    x-axis ["2026-12-04", "2026-12-12", "2026-12-13", "2026-12-18", "2026-12-23", "2026-12-24", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 8 --> 26
    line [9, 10, 11, 12, 13, 14, 23, 24, 25, 25]
```

2026-12-04 9 → 2027-01-02 25（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `51da2e656337` · [字段定义](../../DATASET.md)*
