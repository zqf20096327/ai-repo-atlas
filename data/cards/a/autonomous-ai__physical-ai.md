# autonomous-ai/physical-ai

⭐ 701 · Rust · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/autonomous-ai/physical-ai) · [官网](https://autonomous.ai/lamp) · 组织维护

**开源机器人操作系统：让 AI agent 控制实体机器人**

面向 agentic robotics 的开源操作系统，将 AI agent 与机器人硬件连接：提供感知（视觉、听觉）、知识层、三级速度的大脑（反射/快思考模型/慢思考 agent）与动作执行层，各层以 topic/service 消息通信。开发者通过 Python SDK（physical-ai-sdk）或 npm 包编程虚拟或真实机器人（Lamp、Reachy Mini、Unitree Go2-W 等），支持部署程序到机器人本体独立运行，并提供 hackathon 用虚拟环境与评测提交机制。需 Python 3.10-3.13 或 Node.js 22+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- pip 安装 SDK 后可在本机运行虚拟机器人（pai robot new lamp）
- topic/service 两种消息机制连接各层程序，支持 WebSocket 语言
- pai program deploy 将程序部署到真实机器人上独立运行
- 支持接入 Claude Code、Codex、OpenClaw 等 agent

## 适用场景

- 在虚拟环境里为机器人编写反应程序并部署到真实硬件
- 为机器人编写无代码的物理技能（skill）
- 参加 hackathon，为 DJ 俱乐部等虚拟房间编写并提交机器人程序
- 自建可发布、可评分的虚拟机器人环境

## 场景标签

 · 领域:机器人/具身智能开发平台

## 证据(README 行号)

> L9: **PhysicalAI** is the open-source operating system that brings them together. **Give any agent a body**: eyes, ears,
> L77: You need Python 3.10 to 3.13, ideally in a virtual environment.
> L80: pip install physical-ai-sdk

## 星数曲线

```mermaid
xychart-beta
    title "autonomous-ai/physical-ai 星数(近 14 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 606 --> 709
    line [614, 617, 618, 653, 669, 674, 675, 677, 680, 683, 693, 696, 701, 701]
```

2026-12-17 614 → 2027-01-02 701（+87）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `46c2948be4de` · [字段定义](../../DATASET.md)*
