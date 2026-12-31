# onzag/dreamengine

⭐ 13 · JavaScript · AGPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/onzag/dreamengine) · [官网](https://WildReality.org) · 个人维护

**面向创作者的 LLM 驱动角色扮演/世界模拟引擎**

基于 Electron 的 LLM 角色扮演与模拟引擎（源自 RStory 原型），用于在共享模拟现实中运行多个具备模拟心智与身体的 AI agent。核心机制包括：物品持久化、角色演化与关系纽带系统、角色各自的视角（perspective）、模拟时空、基于嵌入与 NLI 分类的集体心智记忆数据库、wander 潜事件优化系统、动态上下文扩展。角色/世界/物品以沙箱 JavaScript 脚本定义，不兼容角色卡。维护者声明为进行中的项目，尚未达到可用于生产的稳定版本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 物品持久化与强制世界布局：位置、物品、姿态状态被持续跟踪
- 基于嵌入与 NLI 分类器的集体心智共享记忆数据库
- 角色/世界/物品均为沙箱 JavaScript 脚本，行为可完全自定义
- 动态指数扩展上下文与 wander 潜事件机制

## 适用场景

- 构建带一致世界状态的 LLM 角色扮演游戏
- 患者疾病进展或应急响应训练等社会模拟
- 以脚本自定义角色行为、任务与事件的世界观创作

## 场景标签

`Agent 框架` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L6: AI Simulation Engine created based on the RStory prototype, now written as an electron app that can be used to evolv
> L74: ### Works with any underlying model
> L121: DreamEngine ditches the concept of character cards, it's just not how it works, instead characters, worlds and ite

## 星数曲线

```mermaid
xychart-beta
    title "onzag/dreamengine 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-09", "2026-12-31"]
    y-axis "stars" 11 --> 14
    line [12, 13, 13]
```

2026-12-02 12 → 2026-12-31 13（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `664acfe51df1` · [字段定义](../../DATASET.md)*
