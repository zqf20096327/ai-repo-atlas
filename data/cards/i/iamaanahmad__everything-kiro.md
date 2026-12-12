# iamaanahmad/everything-kiro

⭐ 32 · 推送 2026-11-16 · [GitHub](https://github.com/iamaanahmad/everything-kiro) · 个人维护

**为 Kiro IDE 用户提供配套配置：agents、hooks、skills、steering 模板**

一组与 Kiro IDE 当前 schema 保持同步的配置集合，包含 .kiiro 目录结构下的 steering 文件、hooks JSON、权限 YAML、8 个自定义 agent、specs 工作流、powers、workflow recipe 及 MCP 配置模板。安装方式为 git clone 后将 .kiro 文件夹复制进工作区，再编辑 mcp.json 替换占位符凭证。README 同时承担兼容性文档角色，逐条说明各机制的工作方式与引入版本；明确不包含 Crew manifest 与自主编排工作流。MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 覆盖 steering/hooks/permissions/agents/specs/powers/workflows/MCP 的完整 .kiro 配置模板
- 8 个自定义 agent 各自带工具作用域，可会话中途切换并保留历史
- hook 支持 12 种触发器，部分触发器可以退出码 2 阻断操作
- 配置与 Kiro 版本（IDE/CLI）逐条对应标注引入版本

## 适用场景

- 把整套 .kiro 配置放入工作区，快速获得 agent/hook/skill 配置
- 按 Spec 工作流生成 requirements/design/tasks 三阶段文件
- 参考 examples/permissions.yaml 配置能力级权限规则
- 为 Kiro CLI 的 Crew 复用已有 steering、hooks 与 agent 配置

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: **A collection of Kiro IDE configurations — agents, hooks, steering files, powers, and skills — kept in sync with Ki
> L27: `manual` and `auto` steering files show up as slash commands (`/filename`). This replaced the old "manual hook trig
> L157: ## Installation

## 星数曲线

```mermaid
xychart-beta
    title "iamaanahmad/everything-kiro 星数(近 4 点)"
    x-axis ["2026-11-13", "2026-11-21", "2026-12-05", "2026-12-12"]
    y-axis "stars" 30 --> 33
    line [32, 31, 32, 32]
```

2026-11-13 32 → 2026-12-12 32（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `3f27678a4933` · [字段定义](../../DATASET.md)*
