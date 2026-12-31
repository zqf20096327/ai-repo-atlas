# tan000tan/dsh-solidworks

⭐ 10 · Python · AGPL-3.0 · 推送 2026-12-29 · [GitHub](https://github.com/tan000tan/dsh-solidworks) · 个人维护 · 中文 README

**让 AI 助手通过 MCP 驱动本机 SolidWorks 建模的插件**

dsh-solidworks 由一个 MCP 服务器和 DeepSeek Harness 插件组成，通过 SolidWorks COM API 在本地驱动桌面版 SolidWorks：读取模型、测量、以及在用户选定权限模式下创建和修改几何。默认 read-only 模式仅发布 26 个读取工具，standard/full 模式逐步开放建模与破坏性操作，高危调用需交互式确认且禁止自我批准。仅验证过 SolidWorks 2026 SP4.1，需 Node.js ≥22.12 与 Python 3.10+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 89 个 MCP 工具 + 3 个宿主元工具，覆盖零件、装配、出图、测量、验证
- 三级权限模式（read-only/standard/full）与插件运行时策略门控，禁止自我批准
- 装配图 IR 声明式执行与 SPADA 几何验证（体积/包围盒/干涉数断言）
- 本地运行，不涉及云端 CAD 服务

## 适用场景

- 用对话式 AI 助手操作已打开的 SolidWorks 文档做建模与修改
- 对模型做质量属性、B-Rep 拓扑等自动化检查与导出 DXF/STEP
- 通过装配图 IR 生成多零件装配件并做干涉检查

## 场景标签

`AI 助手` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L8: > An MCP server plus DeepSeek Harness plugin that connects an AI assistant to the SolidWorks desktop session running
> L21: `dsh-solidworks` runs a local MCP server that drives SolidWorks through its COM API. DeepSeek Harness (or any stand
> L65: The registry currently exposes **89 MCP tools + 3 host meta-tools** (`solidworks_status`, `solidworks_confirm`, `so

## 星数曲线

```mermaid
xychart-beta
    title "tan000tan/dsh-solidworks 星数(近 2 点)"
    x-axis ["2026-12-26", "2026-12-31"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-26 10 → 2026-12-31 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `599b29c4ecbd` · [字段定义](../../DATASET.md)*
