# zhangl1001/civil-ai

⭐ 40 · TypeScript · MIT · 推送 2026-11-08 · [GitHub](https://github.com/zhangl1001/civil-ai) · [官网](https://github.com/zhangl1001/civil-ai/releases/latest) · 个人维护 · 中文 README

**面向教育开发者的本地优先自适应教学 Agent 基础实现**

为 iOS 与 Web 构建自适应教育 Agent 提供可复用基础层，涵盖提供方中立的 Agent 运行时、学习证据、掌握度投影、规划、结构化内容、SQLite/IndexedDB 持久化与安全边界；内置的中国公务员考试应用是端到端参考适配器。技术栈为 Vue 3 + TypeScript + Capacitor。需要 Node.js 20.19+/npm 10，iOS 构建需 macOS 与 Xcode 16+；跨学习领域的可移植性尚未验证，模型凭据需自行在应用设置中配置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 提供方中立的 Agent 运行时：工具/技能注册、检查点、取消与恢复
- 学习证据驱动的掌握度投影与自适应规划契约
- SQLite/IndexedDB 持久化适配器，含迁移、恢复、导入导出
- 构建门禁：40 项仓库检查 + vue-tsc + 生产构建，随每次推送强制执行

## 适用场景

- 构建基于持久学习证据而非聊天记录的教育 Agent
- 在移动端或本地优先客户端运行可恢复的 Agent 工作流
- 通过数据化课程与教学策略接入新的学习领域
- 参考公考应用研究生产形态的自适应辅导实现

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L10: Civil AI is a reusable, local-first foundation for building adaptive education Agents on iOS and Web. It separates 
> L65: |Portable Agent runtime|Agent loop, provider gateway, Tool/Skill registries, context assembly, cancellation, recove
> L74: - Provider-neutral Agent runtime with tools, skills, checkpoints, leases, cancellation, recovery, and controlled co

## 星数曲线

```mermaid
xychart-beta
    title "zhangl1001/civil-ai 星数(近 3 点)"
    x-axis ["2026-11-17", "2026-12-13", "2026-12-16"]
    y-axis "stars" 39 --> 42
    line [41, 40, 40]
```

2026-11-17 41 → 2026-12-16 40（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `0c3591edd3e4` · [字段定义](../../DATASET.md)*
