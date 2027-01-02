# joabgonzalez/ai-agents-skills

⭐ 10 · TypeScript · 推送 2026-06-18 · [GitHub](https://github.com/joabgonzalez/ai-agents-skills) · 个人维护

**跨 11 个编码助手分发 50+ AI agent 技能的模块化 CLI**

npm 分发的 CLI 工具，用于将 50+ 可复用的 AI agent 技能（覆盖 React、TypeScript、测试、架构、认证、Docker、GraphQL 等）安装到 11 个编码助手。机制：将技能克隆到本地缓存，复制到 `.agents/skills/` 共享目录供 8 个通用助手原生读取，并为 Claude Code 等专用助手创建符号链接；支持项目预设、依赖解析（如 react 依赖 typescript）、版本跟踪与多助手同步，安装时还会向 AGENTS.md 写入使用工作流。收集匿名遥测数据，可在 CI 中自动禁用，Apache 2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一次安装同步到 11 个编码助手（通用目录 + 专用符号链接）
- 50+ 技能按框架/测试/架构等类别组织，支持项目预设
- 依赖解析与版本跟踪，remove 命令带依赖检查
- SKILL.md 格式技能，支持自建技能与元工具

## 适用场景

- 为团队多个编码助手统一安装一套前端/后端技能
- 用预设快速初始化项目的 agent 技能配置
- 编写自定义 SKILL.md 并通过 CLI 分发给多个助手

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L3: **v1.8.0** - A modular CLI for distributing reusable AI agent skills across multiple coding assistants.
> L20: 11 agents across two tiers. Install once — all agents stay in sync automatically.

## 星数曲线

```mermaid
xychart-beta
    title "joabgonzalez/ai-agents-skills 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-02"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-30 10 → 2027-01-02 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `8a2be9a74b81` · [字段定义](../../DATASET.md)*
