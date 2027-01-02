# mohameodo/vouy

⭐ 13 · Zig · AGPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/mohameodo/vouy) · [官网](https://vo.uy) · 个人维护

**桌面端 AI 编程 agent：修 bug、写测试、提交前审查**

Vouy 是一个面向桌面（macOS/Windows/Linux）的 AI 编程 agent 应用：用户在项目里请求修 bug、写测试或重构代码，提交前查看改动 diff 并自行运行测试验证。模型来源可选本地模型或托管 provider，在 Settings → Providers 中配置；Crew 功能支持在同一会话中协作多个 agent，并可在运行中排队新请求。README 未提供安装包下载说明，仅给出从源码构建的路径（需 Zig 0.17.1、stable Rust、Bun），另有 CLI 与 JavaScript SDK 的许可说明。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持本地模型或托管 provider 两种模型来源
- 提交前以 diff 形式展示改动供审查
- Crew 多 agent 协作与会话内请求排队
- 提供 CLI 与 JavaScript SDK

## 适用场景

- 让 AI 在本地项目中修 bug、写测试或重构代码
- 提交前审查 AI 改动并自行运行测试验证
- 在同一会话中让多个 agent 协作处理任务

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L1: # Vouy: AI coding agent for your desktop
> L3: Vouy is an AI coding agent for macOS, Windows, and Linux. Ask it to fix a bug, write tests, or refactor code in your

## 星数曲线

```mermaid
xychart-beta
    title "mohameodo/vouy 星数(近 9 点)"
    x-axis ["2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 14
    line [3, 5, 6, 8, 9, 10, 12, 13, 13]
```

2026-12-20 3 → 2027-01-02 13（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `a44872eaf897` · [字段定义](../../DATASET.md)*
