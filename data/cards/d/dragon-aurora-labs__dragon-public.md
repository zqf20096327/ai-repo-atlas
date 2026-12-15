# dragon-aurora-labs/dragon-public

⭐ 6 · HTML · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/dragon-aurora-labs/dragon-public) · 个人维护

**为现有编码 agent 提供工程编排层的框架**

DRAGON 是围绕既有 AI 编码 agent（OpenCode、OpenAI Codex、Google Antigravity 等）的工程编排层，提供项目记忆、任务路由、专项工具、独立审查与检查点续跑等能力，不训练或修改基础模型权重，用户保留自选模型与认证。声明包含 22 个专项 agent、50 个技能、6 个平台适配器、161 项权限测试；基准数字为作者在特定 fixture 上的内部测量，README 自述为 public beta，macOS 与跨 agent 实时续跑未经验证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 为多个编码 agent 提供共享工程核心：记忆、技能、检查点与宿主适配器
- 执行者加独立只读审查者的分工机制，含本地视觉审查
- 本地嵌入（768 维 Nomic）与检索、GRASP 分析、RepoWiki 文件映射
- 检查点续跑、原子写入与陈旧状态检测

## 适用场景

- 在多个编码 agent 间保持工程流程与项目状态一致
- 为 agent 会话中断后的任务恢复保留检查点
- 为编码 agent 增加独立的只读代码审查环节

## 场景标签

`编码 Agent` `Agent 框架` `代码审查` · 领域:Agent 开发

## 证据(README 行号)

> L5:  A universal engineering layer for AI coding agents — memory, routing, specialized tools, independent review and evi
> L7:  One engineering core. Multiple coding agents.
> L37: Modern coding agents can already perform many of these tasks. What is difficult is keeping the work consistent, sel

## 星数曲线

```mermaid
xychart-beta
    title "dragon-aurora-labs/dragon-public 星数(近 3 点)"
    x-axis ["2026-12-10", "2026-12-14", "2026-12-15"]
    y-axis "stars" 3 --> 7
    line [4, 6, 6]
```

2026-12-10 4 → 2026-12-15 6（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 low · 依据 README sha `3ad7d6f21918` · [字段定义](../../DATASET.md)*
