# sabrinaaquino/gondola

⭐ 10 · TypeScript · MIT · 推送 2026-07-17 · [GitHub](https://github.com/sabrinaaquino/gondola) · 个人维护

**本地优先的 Venice AI 语音/视觉伴侣与自改写编码 agent**

以 Venice API 为唯一推理通道的本地单用户工具，包含两个前端：终端编码 harness（读写编辑运行代码，指向自身仓库可自我修改）与带动画形象的 Web 伴侣（语音、视觉、媒体生成、记忆、定时自动化）。内置双层自我改进机制：supervisor 对失败回合执行有界恢复策略；Gondola Lab 读取运行轨迹、以独立评审按目标指标评估候选配置，仅经用户批准后提升变更且可回滚。破坏性操作经 OS 级沙箱（Seatbelt/bwrap）与审批账本治理。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 终端 harness 指向自身仓库即可编辑自身源码
- Gondola Lab 外部控制平面：champion/challenger 评估 + 独立评审 + 批准后提升，变更可逆
- 语音链路：Venice 语音转文字→agent→流式语音，支持随时打断
- 运行时状态快照（身份/目标/预算/审批/检查点）作为事实依据注入每轮

## 适用场景

- 在任意项目目录用自然语言驱动编码 agent 执行调查、改文件、跑命令
- 本地部署一个数据不出机的语音视觉 AI 伴侣
- 通过 Gmail/Slack/Notion 等 MCP 集成与 Telegram 通道扩展 agent 连接
- 用 Lab 对 agent 配置做有界的 A/B 评估与人工审批提升

## 场景标签

`编码 Agent` `语音 Agent` `图像生成` · 领域:编码与开发

## 证据(README 行号)

> L11: Gondola pairs two front ends over one agent core. The terminal harness is a coding agent that reads, writes, edits,
> L13: What makes Gondola more than a chat app is the loop around the agent. An inner loop runs the task, and a supervisor

## 星数曲线

```mermaid
xychart-beta
    title "sabrinaaquino/gondola 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-02"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-31 10 → 2027-01-02 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `1ca61d3c033a` · [字段定义](../../DATASET.md)*
