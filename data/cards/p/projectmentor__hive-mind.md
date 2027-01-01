# projectmentor/hive-mind

⭐ 82 · Python · AGPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/projectmentor/hive-mind) · [官网](https://hivemind.projectmentor.org) · 组织维护

**给 AI agent 提供跨模型、跨机器的本地共享记忆库**

以本地优先、点对点复制方式为多个 AI agent 提供共享事实记录：每台设备保留本地副本与搜索索引，经私有网络（依赖 Tailscale）在设备间同步，无中央服务器。记录分观察/假设/决策/修正等类型，带出处与来源权重，交叉证实提升置信度，单主体重复陈述不加分。通过 CLI（hv）、版本化契约与 MCP 服务器接入，安装器可自动配置 Claude Code 与 Hermes 集成。AGPL-3.0，alpha 阶段，支持 Linux、macOS、WSL2 与 Android Termux。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 本地优先点对点同步，无中央服务器，多机共享记忆
- 记录带出处与置信度模型，支持 supports/contradicts/outcome 关联
- 提供 stdio MCP 服务器与运行时无关的 agent 集成契约
- 可选 hdash 只读仪表盘查看事实、决策与节点健康

## 适用场景

- 多个 agent 在多台机器上协作开发时共享排查结论与设计决策
- 模型或会话更换后，后续 agent 检索此前记录的事实继续工作
- 离线设备（如手机）记录观察，重连后同步给其他 agent

## 场景标签

`Agent 记忆` `多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L13: HiveMind is the memory your agents share. Every device keeps its own copy, and your devices update each other over 
> L75: |**Model and runtime independence**|Bring your preferred agents. They all use the hive the same way, through the CL
> L101: Mem0 and the stock MCP memory server give applications ways to retain and retrieve memory. HiveMind keeps that sha

## 星数曲线

```mermaid
xychart-beta
    title "projectmentor/hive-mind 星数(近 9 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-16", "2026-12-18", "2026-12-21", "2026-12-24", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 74 --> 83
    line [75, 76, 77, 78, 79, 80, 81, 82, 82]
```

2026-12-03 75 → 2027-01-01 82（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `d566e42fd9ad` · [字段定义](../../DATASET.md)*
