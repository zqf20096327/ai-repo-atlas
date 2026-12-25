# seungmanchoi/react-native-fsd-agent-template

⭐ 52 · TypeScript · 推送 2026-12-18 · [GitHub](https://github.com/seungmanchoi/react-native-fsd-agent-template) · 个人维护

**面向开发者的 React Native FSD 模板，内置 Claude Code agent 团队全流程开发**

React Native + Expo + Feature-Sliced Design 的应用模板，附带 10 个 Claude Code agent 与 10 个技能，覆盖从创意调研、PRD 规划、设计系统、FSD 模块脚手架、API 接入、屏幕开发到 QA 审查的流水线，agent 间上下文通过 `_workspace/` 目录传递。上线后提供 `/iterate-app` 持续改进循环（评估→推荐→开发一个切片→验证）。模板本身还预置 AdMob 广告、Firebase 分析、安全令牌存储、应用内评分等生产模块，基于 Harness Engineering 原则设计，含上下文重置、独立评估器、硬阈值等机制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 10 个 Claude Code agent 与 10 个技能构成完整开发流水线（orchestrate 一键编排）
- 上线后 `/iterate-app` 持续改进循环，按 KPI 差距/技术债/覆盖率排序推荐
- 预置 AdMob、Firebase Analytics、expo-secure-store 令牌管理、政策引擎控制的应用内评分等生产模块
- 可选 codegraph（tree-sitter 知识图谱）辅助结构性代码问题，缺失时回退 grep

## 适用场景

- 用 Claude Code 从一条命令自动走完移动应用从创意到 QA 的全流程
- 按 FSD 架构快速搭建带变现与分析模块的 React Native 应用
- 应用上线后用持续改进循环逐步迭代功能

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: A React Native + Expo + Feature-Sliced Design production template that supports AI agent-based full-lifecycle develo
> L9: > **What makes this different?** This template includes 10 Claude Code agents and 10 skills that understand FSD arch

## 星数曲线

```mermaid
xychart-beta
    title "seungmanchoi/react-native-fsd-agent-template 星数(近 4 点)"
    x-axis ["2026-11-26", "2026-12-10", "2026-12-22", "2026-12-25"]
    y-axis "stars" 51 --> 54
    line [52, 53, 52, 52]
```

2026-11-26 52 → 2026-12-25 52（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `bf051687f3ac` · [字段定义](../../DATASET.md)*
