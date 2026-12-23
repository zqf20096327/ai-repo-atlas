# timoncool/prompt-warrior

⭐ 28 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/timoncool/prompt-warrior) · [官网](https://t.me/nerual_dreming) · 个人维护

**读取 AI 编码会话日志生成游戏化角色卡的 agent 技能**

以 Claude Code 技能形式分发：scripts/analyze.py 只读解析 ~/.claude/projects 的 JSONL 日志（Claude Code 开箱即用，Codex CLI、OpenCode、Gemini CLI、Copilot 经文档化日志格式支持），去重消息后计算固定公式指标，生成含 74 个成就、六项量表、标题/等级/职业的角色卡；Claude 仅负责撰写编年史与优劣势文本，render.py 负责渲染卡片。纯 stdlib Python，零依赖、无网络调用、无 API key，100% 本地运行，输出 RU/EN 双语。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 读取本地会话日志（Claude Code 开箱，其余 harness 有文档化格式），只读不修改
- 74 个成就与冻结公式的固定量表，附引用研究的优劣势建议（sources.md）
- LLM 仅撰写编年史与优劣势文本，指标计算与 HTML 渲染由脚本完成
- 100% 本地：stdlib-only Python，零依赖、无网络、无 API key；RU/EN 双语

## 适用场景

- 把自己的 Claude Code 使用记录生成可分享的角色卡 HTML
- 按周/日期范围/单项目查看自己的 prompt 使用习惯统计
- 对比固定量表指标与朋友互相比较使用风格

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L16: Prompt Warrior is an agent skill that reads your local session logs — Claude Code out
> L20: you've been grinding for months without knowing it. Runs 100% locally on stdlib Python —
> L136: deduplicates your messages, computes metrics and writes `profile.json`; Claude authors

## 星数曲线

```mermaid
xychart-beta
    title "timoncool/prompt-warrior 星数(近 4 点)"
    x-axis ["2026-11-24", "2026-12-07", "2026-12-12", "2026-12-23"]
    y-axis "stars" 25 --> 29
    line [26, 27, 28, 28]
```

2026-11-24 26 → 2026-12-23 28（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `592fdb9d0ac8` · [字段定义](../../DATASET.md)*
