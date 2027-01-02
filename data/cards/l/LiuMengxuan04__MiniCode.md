# LiuMengxuan04/MiniCode

⭐ 1,195 · TypeScript · NOASSERTION · 推送 2026-12-20 · [GitHub](https://github.com/LiuMengxuan04/MiniCode) · [官网](https://liumengxuan04.github.io/MiniCode/) · 组织维护 · 中文 README

**轻量终端编码助手，提供 Claude Code 式 agent 工作流**

面向本地开发工作流的终端编码助手，围绕 model→tool→model 循环组织：接受用户请求、检查工作区、调用内置工具（文件、搜索、编辑、命令执行、网页抓取）、写前审查后返回结果。提供全屏 TUI、写前审批、项目级会话持久化与恢复、上下文压缩统计、SKILL.md 本地技能与 MCP 工具接入。支持最多 3 个并发只读子代理，根代理持有代码变更。定位为小型参考实现，适合学习、实验与自定义扩展，另有 Rust/Python/Go/Java 分支实现。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单回合多步工具执行的 model→tool→model 循环
- 写前审查与路径/命令权限检查
- SKILL.md 本地技能发现与 stdio/HTTP MCP 工具接入
- 会话持久化、自动压缩与上下文坍缩

## 适用场景

- 在终端内以 agent 工作流完成代码编辑与检索任务
- 学习 Claude Code 式 agent 架构的参考实现
- 基于小型代码库定制自己的编码工具

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L21: MiniCode is a lightweight terminal coding assistant for local development workflows.
> L23: It provides Claude Code-like workflow and architectural ideas in a much smaller implementation, making it especiall
> L121: - Multi-step tool execution in a single turn, forming a `model -> tool -> model` loop.

## 星数曲线

```mermaid
xychart-beta
    title "LiuMengxuan04/MiniCode 星数(近 18 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-02"]
    y-axis "stars" 1169 --> 1197
    line [1172, 1171, 1182, 1187, 1188, 1189, 1188, 1189, 1190, 1191, 1190, 1192, 1193, 1192, 1193, 1194, 1195, 1195]
```

2026-12-03 1,172 → 2027-01-02 1,195（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `c21ea9f3dc33` · [字段定义](../../DATASET.md)*
