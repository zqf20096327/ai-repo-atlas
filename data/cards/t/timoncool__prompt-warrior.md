# timoncool/prompt-warrior

⭐ 28 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/timoncool/prompt-warrior) · [官网](https://t.me/nerual_dreming) · 个人维护

**将 AI 编码会话日志转化为游戏化角色卡的 Claude Code 技能**

以 agent skill 形式安装到 Claude Code（或作为插件），读取本地会话日志（Claude Code 开箱即用，Codex CLI/OpenCode/Gemini CLI/Copilot 按文档化日志格式支持），计算 74 项成就、六项固定刻度指标、令牌经济与战斗习惯等数据；编年史与优劣势由 Claude 生成，指标计算由 stdlib Python 脚本离线完成，渲染为内嵌小组件与自包含 HTML 卡片。仅 stdlib Python，零依赖、无网络调用、无 API key。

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

- 读取 ~/.claude/projects JSONL 日志（只读），脚本 analyze.py 计算指标并输出 profile.json
- 74 项成就、固定刻度公式（SCALE）、稀有度卡片展示
- 编年史与优劣势由 Claude 撰写，HTML 渲染由脚本完成
- 支持 RU/EN 双语，可通过 /plugin marketplace 安装

## 适用场景

- 生成自己 AI 编码会话的游戏化个人档案卡片
- 查看一周或指定项目范围内的指标变化与新解锁成就
- 基于自带引用来源的指标建议改进提示词习惯

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L16: Prompt Warrior is an agent skill that reads your local session logs — Claude Code out
> L105:    git clone https://github.com/timoncool/prompt-warrior ~/.claude/skills/prompt-warrior
> L135: Under the hood: `scripts/analyze.py` reads `~/.claude/projects` JSONL logs (read-only),

## 星数曲线

```mermaid
xychart-beta
    title "timoncool/prompt-warrior 星数(近 4 点)"
    x-axis ["2026-11-27", "2026-12-07", "2026-12-12", "2026-12-26"]
    y-axis "stars" 25 --> 29
    line [26, 27, 28, 28]
```

2026-11-27 26 → 2026-12-26 28（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `affc0e48ccce` · [字段定义](../../DATASET.md)*
