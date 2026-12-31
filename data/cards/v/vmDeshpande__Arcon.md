# vmDeshpande/Arcon

⭐ 30 · TypeScript · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/vmDeshpande/Arcon) · 个人维护

**本地优先的认知架构框架，构建有记忆与人格的持久数字伴侣**

以 TypeScript monorepo 形式提供的认知架构，将长期记忆（SQLite 存储、生命周期状态、置信度/重要度评分、冲突与重复检测）、实体知识图谱、人格（身份/情绪/心情/兴趣）、经验反思与意图分类等实现为独立组件，围绕 Qwen3-4B + 自有 LoRA 的本地推理服务（FastAPI）运行聊天。核心认知系统经 543 项自动化测试验证，开发当前处于暂停状态，桌面 UI 不在范围内。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 长期记忆生命周期管理（ACTIVE/OBSOLETE/CONTRADICTED/SUPERSEDED 等 6 态）
- 实体知识图谱与可审计记忆（来源/置信度/重要度/证据计数）
- 认知核心：意图分类、策略决策、上下文不足时的澄清路由
- 本地推理验证：Qwen3-4B + Arcon V1 LoRA，RTX 3050 上端到端可用

## 适用场景

- 构建长期记住我偏好与项目背景的本地数字伴侣
- 研究将记忆、情绪、人格拆分为独立模块的认知架构
- 在本地离线环境下运行带持久记忆的对话实体

## 场景标签

`Agent 记忆` `知识图谱` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L43: The long-term vision of Arcon is to create a persistent digital companion capable of:
> L122: The runtime never returns raw context as a response. The model remains responsible for natural-language understand
> L311: |**ai**|Chat orchestration, cognitive core, prompt generation, inference provider|

## 星数曲线

```mermaid
xychart-beta
    title "vmDeshpande/Arcon 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-30", "2026-12-31"]
    y-axis "stars" 28 --> 31
    line [29, 30, 30]
```

2026-12-02 29 → 2026-12-31 30（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `a52e79f131af` · [字段定义](../../DATASET.md)*
