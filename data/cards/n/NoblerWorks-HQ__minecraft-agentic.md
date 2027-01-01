# NoblerWorks-HQ/minecraft-agentic

⭐ 16 · JavaScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/NoblerWorks-HQ/minecraft-agentic) · [官网](https://noblerworks.com/) · 组织维护

**多 agent LLM 团队在 Minecraft 中按一句提示自动建造，浏览器观看**

开源的 Minecraft 自动建造工具：输入一句描述（或选预设），LLM 生成建造计划，四个 Mineflayer 机器人分工逐块搭建，画面流到浏览器内的 3D 观看器。默认使用免费内置程序化建筑库，无需 API key 与 Minecraft 账号；可选接入 Gemini/Claude/OpenAI/Ollama。内置世界校验（读取游戏世界补漏块）与可选的视觉模型评审。要求 Docker 与 Node.js 22+，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四个 Mineflayer 机器人按角色分工协作建造（石匠/木匠/装饰/景观）
- 默认内置免费建筑库，无需 API key 与 Minecraft 账号
- 建造后自动重读世界补齐缺失方块，可选视觉模型评审打分
- ops 原语层将模型输出压缩为形状指令并校验方块名

## 适用场景

- 不拥有 Minecraft 也能在浏览器看 AI 建造城堡
- 输入自定义描述生成专属建筑
- 教育/演示场景展示多 agent 协作

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L19: *An open-source multi-agent AI Minecraft builder: an LLM (Claude, Gemini, GPT, Ollama - or a
> L41: Type one line - *"a haunted mansion with a graveyard"* - and an AI turns it into a build
> L54: You need **Docker** and **Node.js 22+** (24 recommended, see `.nvmrc`).

## 星数曲线

```mermaid
xychart-beta
    title "NoblerWorks-HQ/minecraft-agentic 星数(近 6 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-18", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 11 --> 17
    line [12, 13, 14, 15, 16, 16]
```

2026-12-03 12 → 2027-01-01 16（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `068e0dfc8145` · [字段定义](../../DATASET.md)*
