# ai-freer/fortune-skill

⭐ 47 · JavaScript · NOASSERTION · 推送 2026-11-03 · [GitHub](https://github.com/ai-freer/fortune-skill) · 个人维护 · 中文 README

**面向 agent 平台的中国传统命理分析技能（八字+紫微斗数）**

以 SKILL.md 形式分发的 agent 技能：用户通过自然语言提供出生信息，agent 调用排盘脚本输出 JSON，再结合 references/ 中的典籍规则生成命理分析报告。采用三层架构：脚本按规则排盘、知识层提供典籍参考、LLM 负责综合表达；内置时间校正流程（夏令时、UTC 瞬时、地方视太阳时近似）。通过 exec 调用命令行脚本，无需 MCP 或 HTTP 服务。依赖 Node.js 18+ 与 Python 3.9+。许可为 PolyForm Noncommercial，仅限非商用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三层计算架构：脚本排盘、典籍知识、LLM 综合分析分离
- JSON-first 输出，所有排盘脚本 stdout 返回结构化 JSON
- 时间校正：夏令时解析、UTC 瞬时、地方视太阳时近似与边界拒绝
- 支持 Claude Code/Codex/Cursor/Trae 等 agent 平台的触发词调用

## 适用场景

- 在 Claude Code 等对话里说"算八字"直接获得命盘分析
- 生成包含流年、合婚、格局判定的结构化命理报告
- 对出生时间做夏令时与地方视太阳时的精确校正排盘

## 场景标签

 · 领域:文化娱乐/agent 技能

## 证据(README 行号)

> L37: 为 OpenClaw agent 构建一个中国传统命理分析 Skill，支持紫微斗数和八字命理两大体系。用户通过自然语言对话提供出生信息，系统自动排盘并结合经典典籍进行专业分析。
> L94: Layer 1 按明确规则计算排盘（精度限制见下文，LLM 不自行推算干支），Layer 2 提供系统化的专业知识，Layer 3 发挥 LLM 的综合分析和表达能力。
> L166: 所有计算通过 exec 调用命令行脚本。不需要 MCP 协议、HTTP Server、特殊 SDK；克隆后按“安装”章节安装 Node.js 和 Python 依赖即可使用。任何能执行 shell 命令的 agent 都能用：

## 星数曲线

```mermaid
xychart-beta
    title "ai-freer/fortune-skill 星数(近 9 点)"
    x-axis ["2026-10-31", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-12", "2026-11-14", "2026-11-26", "2026-11-27", "2026-12-03"]
    y-axis "stars" 34 --> 48
    line [37, 40, 35, 41, 43, 44, 45, 46, 47]
```

2026-10-31 37 → 2026-12-03 47（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `b4cfe399f042` · [字段定义](../../DATASET.md)*
