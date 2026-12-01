# seungmanchoi/react-native-fsd-agent-template

⭐ 52 · TypeScript · 推送 2026-11-23 · [GitHub](https://github.com/seungmanchoi/react-native-fsd-agent-template) · 个人维护

**配合 Claude Code 的 React Native+Expo FSD 应用开发模板**

React Native + Expo + Feature-Sliced Design 项目模板，内置 10 个 Claude Code agent 与 10 个 skill，按阶段管线执行：从创意研究、PRD 规划、设计系统、FSD 模块脚手架、API 集成、界面开发到 QA 验证，agent 间通过 _workspace/ 目录传递上下文。上线后由 /iterate-app 循环持续迭代。模板另预置广告（AdMob）、Firebase 分析、安全令牌存储、应用内评分等生产模块，基于 Anthropic Harness Engineering 指南设计，支持生成-Evaluator 分离与硬性通过阈值。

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

- 10 个 Claude Code agent 与 10 个 skill 组成的全周期开发管线
- 生成与评估分离（builder 与 reviewer/inspector 独立）及 0 错误硬阈值
- 预置 AdMob、Firebase Analytics/Crashlytics、expo-secure-store、应用内评分等生产模块
- 上线后 /iterate-app 持续改进循环，按 KPI 差距/技术债/覆盖率排序

## 适用场景

- 用一条 'Make an app' 命令让 agent 管线自动走完从创意到 QA 的开发流程
- 以 FSD 架构规范新起 React Native + Expo 移动应用项目
- 上线后通过迭代循环按价值排序持续开发新功能切片

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: A React Native + Expo + Feature-Sliced Design production template that supports AI agent-based full-lifecycle develo
> L9: > **What makes this different?** This template includes 10 Claude Code agents and 10 skills that understand FSD arch

## 星数曲线

```mermaid
xychart-beta
    title "seungmanchoi/react-native-fsd-agent-template 星数(近 5 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-11-06", "2026-11-08", "2026-12-01"]
    y-axis "stars" 50 --> 53
    line [51, 52, 51, 52, 52]
```

2026-10-29 51 → 2026-12-01 52（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `95110d0ad849` · [字段定义](../../DATASET.md)*
