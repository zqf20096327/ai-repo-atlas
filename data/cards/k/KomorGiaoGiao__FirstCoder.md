# KomorGiaoGiao/FirstCoder

⭐ 249 · Python · MIT · 推送 2026-12-13 · [GitHub](https://github.com/KomorGiaoGiao/FirstCoder) · [官网](https://komorgiaogiao.github.io/FirstCoder/) · 个人维护 · 中文 README

**可读源码的本地 Python 编码 Agent，供学习与日常使用**

一个真实可运行的本地编码 Agent：带 Textual TUI、工具调用、权限确认、会话持久化与上下文压缩。除日常使用外，强调内部机制可读——约 25k 行 Python、模块边界清晰，配有架构文档与阅读指南、pytest 测试和一个 Harbor 评测集成。支持 /goal 工作流（planner 生成 DAG、逐节点评估），配置走 TOML 文件，API key 存于环境变量。面向想学习、修改、扩展编码 Agent 的开发者。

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

- Textual TUI 内可见 agent loop、工具调用、权限提示与会话状态
- Write/Edit 前展示 unified diff 审查，拒绝可附反馈让模型修改
- /goal 规划器生成带依赖与验收标准的 DAG，逐节点独立评估
- 会话持久化、resume/fork（仅 v3 schema）与上下文压缩

## 适用场景

- 学习编码 Agent 的内部实现（工具调用、权限、压缩）
- 在本地日常使用一个可审查源码的编码助手
- 在此基础上改造为个人作品集或简历项目

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5:  A local Python coding agent built to make agent internals visible.
> L16: FirstCoder is a real, runnable local coding agent with a Textual TUI, tool calling, permissions, sessions, and cont
> L134: Provider support is centered on the OpenAI Chat Completions-compatible path and a native Anthropic Messages API ad

## 星数曲线

```mermaid
xychart-beta
    title "KomorGiaoGiao/FirstCoder 星数(近 13 点)"
    x-axis ["2026-11-15", "2026-11-18", "2026-11-19", "2026-11-22", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-05", "2026-12-10", "2026-12-12", "2026-12-14"]
    y-axis "stars" 238 --> 250
    line [239, 240, 242, 243, 244, 245, 246, 245, 246, 247, 248, 249, 249]
```

2026-11-15 239 → 2026-12-14 249（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `22bf3dd4bd8f` · [字段定义](../../DATASET.md)*
