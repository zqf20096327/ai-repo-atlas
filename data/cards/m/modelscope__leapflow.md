# modelscope/leapflow

⭐ 39 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/modelscope/leapflow) · 组织维护 · 中文 README

**连接 LLM 与物理设备/桌面的实时信号 agent 运行时**

以「一切皆信号」为框架的 Physical RSI 基础设施：虚拟信号（IM、OS 事件、网页）与物理信号（机械臂、相机、仪器、IoT）进入同一管道，经 OODA 循环完成观察、上下文、决策与行动。运行时可兼作编码/办公桌面 agent，支持飞书、钉钉、Telegram、Slack 等桥接；演示与执行结果回流为证据，生成可复审的技能草稿与蒸馏知识。通过 pip 安装，以 TUI/daemon 形式运行，需配置 OpenAI 兼容或 Anthropic 端点的 LLM；物理任务需对应硬件与适配器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 虚拟与物理信号统一管道，OODA 循环驱动观察与行动
- 演示学习/执行反馈/能力演化三条学习路径，产出可复审技能草稿
- 插件化扩展点：工具、IM 桥接、推理后端、设备传输、视觉处理
- 证据、建议与执行权限分离，变更需治理审批

## 适用场景

- 让 LLM 通过相机观察与设备反馈规划并执行机械臂任务
- 从演示视频生成机器人技能草稿并复审
- 用同一个 agent 处理编码、办公文档与第三方 IM 应用任务
- 跨本地与边缘节点接入多台设备并按节点路由请求

## 场景标签

`Agent 框架` `编码 Agent` `AI 助手` `GUI 自动化` · 领域:Agent 开发

## 证据(README 行号)

> L21: LeapFlow is **Physical RSI (recursive self-improvement) infrastructure**: virtual signals (IM, OS events, web) and 
> L23: The same runtime doubles as a desktop agent for coding, office and document work, and third-party apps (Feishu, Din

## 星数曲线

```mermaid
xychart-beta
    title "modelscope/leapflow 星数(近 7 点)"
    x-axis ["2026-12-03", "2026-12-13", "2026-12-24", "2026-12-25", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 10 --> 41
    line [12, 14, 15, 36, 37, 39, 39]
```

2026-12-03 12 → 2027-01-02 39（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `a2e466d10768` · [字段定义](../../DATASET.md)*
