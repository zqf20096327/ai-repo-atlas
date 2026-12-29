# alp82/aistack

⭐ 49 · TypeScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/alp82/aistack) · [官网](https://aistack.to) · 个人维护

**给开发者和团队的 AI 技术栈发现、比较与分享平台**

类似 StackShare 的 AI 技术栈平台，含 Web 应用（aistack.to）与 npm CLI 两部分：Web 端按技术栈组织工具、框架与配置，支持并排比较、社区分享与 fork；CLI 测量本地 AI 编码会话的用量统计（每 6 小时自动同步，可关闭），并同步项目中的 AI 配置文件（.cursorrules、CLAUDE.md、AGENTS.md、MCP 配置、skills 等），可在其他机器一键写入该配置。隐私设计上仅上传计数、模型与工具名等统计，提示词、代码与文件路径不上传。认证支持邮箱密码与 Google SSO。贡献者可用 pnpm 从源码运行 Web 应用（依赖 Node.js、Convex 后端）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按技术栈组织工具发现、并排比较与社区分享
- CLI 从本地 AI 编码会话测量用量并自动同步（默认每 6 小时）
- collect/create 命令在仓库与机器间同步 AI 配置文件
- 隐私边界明确：仅上传统计，不上传提示词与代码

## 适用场景

- 为新 AI 应用选型时发现并比较不同工具栈
- 把团队的 AI 配置（规则、提示、MCP）同步到新机器
- 跟踪自己使用各 AI 工具的用量与成本

## 场景标签

 · 领域:开发者工具/技术栈选型

## 证据(README 行号)

> L19: AI Stack helps developers and teams **discover, compare, and share AI technology stacks**. Whether you are building
> L33: AI Stack has two surfaces that work together: the **web app** where you browse and publish, and the **CLI** that br
> L45: 2. **The CLI** (`@use-aistack/cli`) - a small tool that measures local AI coding sessions, syncs project config fil

## 星数曲线

```mermaid
xychart-beta
    title "alp82/aistack 星数(近 5 点)"
    x-axis ["2026-11-30", "2026-12-15", "2026-12-23", "2026-12-26", "2026-12-29"]
    y-axis "stars" 48 --> 51
    line [50, 49, 50, 49, 49]
```

2026-11-30 50 → 2026-12-29 49（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `272c4616bf57` · [字段定义](../../DATASET.md)*
