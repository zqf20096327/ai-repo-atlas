# Resource-Hacker/obsidience

⭐ 23 · Python · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/Resource-Hacker/obsidience) · [官网](https://resource-hacker.github.io/obsidience/) · 个人维护

**本机运行的图原生 Agent 框架与 Linux 桌面壳，语音驱动的执行代理**

在用户自有机器上运行一个 Executive Agent，以经人工 Review 的知识图谱（Markdown wiki，OKF v0.3）替代提示词堆叠；语音与聊天进入同一 Google ADK 会话循环，配备唤醒词、NVIDIA NeMo/Nemotron 流式识别、Pocket TTS 语音通路与 HassIL 零模型调用反射。含 Darwin/Alexandria/Heimdall 专家 Agent、Hindsight 分 Agent 记忆库、codebase-memory-mcp 代码图，以及 Hyprland + Quickshell 桌面壳上的实时 3D 图渲染。基于 Python venv 与 requirements 安装，模型权重与硬件配置由操作者自行提供。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Executive Agent 以可 Review 的知识图谱（BM25+dense 混合检索）作为知识来源
- 实时语音通路：唤醒词、流式识别、提前应答与 barge-in，本地 llama.cpp 运行 Gemma 模型
- 专家 Agent（Darwin 研究、Alexandria 策展、Heimdall 审计自愈）与 Hindsight 分 Agent 记忆
- Hyprland + Quickshell 桌面壳与实时 3D 知识/记忆/代码图

## 适用场景

- 在本机以语音和聊天驱动一个有知识库与记忆的个人 Agent
- 让多个专家 Agent 协作研究、策展并维护经审核的知识 wiki
- 在 Linux 桌面上以 3D 图可视化 Agent 的推理路径与记忆召回

## 场景标签

`Agent 框架` `语音 Agent` `Agent 记忆` `知识图谱` · 领域:Agent 开发

## 证据(README 行号)

> L3: **A graph-native, local-first agent harness and Linux desktop shell.**
> L13: Obsidience runs an Executive Agent on your own machine and gives it a maintained
> L86: > stop talking. My core reasoning happens on a local model through the Google ADK

## 星数曲线

```mermaid
xychart-beta
    title "Resource-Hacker/obsidience 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-31", "2027-01-02"]
    y-axis "stars" 20 --> 24
    line [21, 23, 23]
```

2026-12-04 21 → 2027-01-02 23（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `44a332fb4813` · [字段定义](../../DATASET.md)*
