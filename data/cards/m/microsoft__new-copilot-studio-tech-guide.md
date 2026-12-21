# microsoft/new-copilot-studio-tech-guide

⭐ 21 · Astro · MIT · 推送 2026-11-13 · [GitHub](https://github.com/microsoft/new-copilot-studio-tech-guide) · [官网](https://microsoft.github.io/new-copilot-studio-tech-guide/) · 组织维护

**Copilot Studio 代理与工作流的示例站点与可部署样例**

微软发布的展示站点与可部署样例，面向 Power Platform 环境中的 Copilot Studio Agents 与 Workflows 体验。仓库包含 Astro 构建的文档站点、可导入的 Copilot Studio 解决方案（含 4 个代理与 4 个内联 MCP 连接器），以及一条命令式引导部署脚本，全部运行在 Power Platform 内、无需外部服务器。README 声明该样例已迁移至 Copilot Studio Gallery 的 BlastBox Omega 页面，最新部署说明以新页面为准。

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

- 包含 4 个代理（零售助理、退货客服等）与 4 个内联 MCP 连接器
- 一条命令引导部署，需 Node 18+、pac CLI 与 az CLI
- Astro 站点提供场景走查与文档，npm 构建本地开发
- 全部运行于 Power Platform，无外部服务器

## 适用场景

- 在 Power Platform 环境中部署 Copilot Studio 代理示例
- 参考零售场景走查学习代理与 MCP 连接器配置
- 复用解决方案包搭建自有代理场景

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L3: A showcase site and deployable sample for the Agents and Workflows experience in Microsoft Copilot Studio.
> L21: Four agents (flagship Store Associate Assistant, self-serve Returns & Service Assistant,

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/new-copilot-studio-tech-guide 星数(近 2 点)"
    x-axis ["2026-11-22", "2026-12-21"]
    y-axis "stars" 20 --> 22
    line [21, 21]
```

2026-11-22 21 → 2026-12-21 21（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `ffb5a8da1816` · [字段定义](../../DATASET.md)*
