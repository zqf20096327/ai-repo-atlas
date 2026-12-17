# dreamscroll-lab/asamana

⭐ 171 · Python · Apache-2.0 · 推送 2026-12-11 · [GitHub](https://github.com/dreamscroll-lab/asamana) · 组织维护 · 中文 README

**AI 驱动的涌现叙事引擎：多智能体自主演绎故事**

给定一个主题，Asamana 生成一个共享世界与一组 AI 角色，每个角色具备人格、记忆、情绪、需求与目标，行动无预置剧本，故事由角色互动涌现。认知循环以五阶段流水线（感知→动机→决策→行动→反馈）确定性编排，阶段间以结构化 JSON 传递以限制幻觉扩散；LLM、嵌入、向量存储均可插拔，任意 OpenAI 兼容端点可用并支持按场景路由不同模型。提供导演模式（俯瞰并可干预）与演员模式（扮演单个角色）。限制：处于早期开发，API 与存档格式可能变动，提示与生成内容目前为中文；创建世界需 API key，运行消耗较大（35 步约 2.5M–4.2M tokens）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 五阶段认知流水线：perception→motivation→decision→action→feedback，阶段独立可测
- 双记忆流（事实流/体验流）与基于近因-重要性-相关性的记忆检索及反思机制
- 导演模式与演员模式两种观测/参与方式
- LLM、嵌入、向量存储可插拔，按场景路由不同模型

## 适用场景

- 输入一个主题，观看多个 AI 角色自主互动涌现的故事
- 以演员模式扮演世界中的某个角色，从内部探索故事
- 用审计工具检查已生成世界的叙事质量与 LLM 调用轨迹

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L12: **Asamana is an AI-driven emergent narrative engine.**
> L38: - **Staged orchestration**: cognition follows five stages, `perception → motivation → decision → action → feedback`
> L54: - **LLM access**: any OpenAI-compatible endpoint works out of the box, with no code changes, and different scenes c

## 星数曲线

```mermaid
xychart-beta
    title "dreamscroll-lab/asamana 星数(近 8 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-22", "2026-11-23", "2026-11-30", "2026-12-06", "2026-12-07", "2026-12-17"]
    y-axis "stars" 161 --> 172
    line [162, 163, 165, 167, 168, 170, 171, 171]
```

2026-11-18 162 → 2026-12-17 171（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `7ae7757e0895` · [字段定义](../../DATASET.md)*
