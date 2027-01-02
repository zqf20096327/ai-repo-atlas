# joyozhang333-lgtm/human-design-llm

⭐ 21 · Python · MIT · 推送 2026-12-28 · [GitHub](https://github.com/joyozhang333-lgtm/human-design-llm) · [官网](https://humandesign.guichu.chat) · 个人维护 · 中文 README

**可自部署的人类图排盘与中文解读 Web 产品和 Agent Skill**

面向人类图（Human Design）爱好者的中文优先工具包：输入出生日期、时间与地点即生成结构化排盘 JSON、BodyGraph SVG 与类型/权威/人生角色等中文解读；只记得出生时段时可做区间采样对照。以四种形态提供：自托管 Web 产品（FastAPI + React）、Python 库与 CLI、Web API，以及可安装到 Codex、Claude Code 等宿主的 Agent Skill。AI 对话默认本地处理，勾选同意后才向 DeepSeek 发送脱敏盘面；LLM 未配置时有本地 fallback。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 排盘生成稳定 HumanDesignChart JSON 与固定模板 BodyGraph SVG
- Agent Skill 一条命令安装到 Codex、Claude Code、DeepSeek Harness、OpenClaw、WorkBuddy 等宿主
- LLM 产品包含 facts/prompt/validator/cache/fallback 与防编造校验
- 提供 Web API（/api/charts、/api/chat 等）与 pytest 评估基础设施

## 适用场景

- 自托管一套人类图排盘与中文解读网站
- 给 AI Agent 安装人类图技能，用结构化盘面代替模型猜测
- 只记得出生时段时比较同日多个时刻的盘面差异
- 基于盘面继续追问天赋、职业、关系等主题

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L13: **Human Design LLM** 是 HumanDesign.guichu.chat 的完整开源代码。它既是一个可直接使用和自托管的人类图 Web 产品，也是一个可安装到 **Codex、Claude Code、DeepS
> L44: |人类图排盘|输入出生日期、准确时间和出生地，生成稳定的 `HumanDesignChart` JSON|
> L52: |AI 对话|基于盘面事实、地图上下文和会话历史继续追问，不只重复报告|

## 星数曲线

```mermaid
xychart-beta
    title "joyozhang333-lgtm/human-design-llm 星数(近 6 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-10", "2026-12-14", "2026-12-21", "2027-01-02"]
    y-axis "stars" 16 --> 22
    line [17, 18, 19, 20, 21, 21]
```

2026-12-04 17 → 2027-01-02 21（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `f465d9e1409b` · [字段定义](../../DATASET.md)*
