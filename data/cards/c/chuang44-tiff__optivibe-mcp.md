# chuang44-tiff/optivibe-mcp

⭐ 39 · Python · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/chuang44-tiff/optivibe-mcp) · [官网](https://github.com/chuang44-tiff/optivibe-mcp/blob/main/demos/demo-0-2-8/README.md) · 个人维护

**给 Claude Code 接入 Zemax OpticStudio 镜头设计工具的 MCP 服务器**

optivibe-mcp 是一个 MCP 服务器与 Claude Code 插件，为编码 agent 提供 96 个经 ZOS-API 驱动 Zemax OpticStudio 的类型化工具，覆盖镜头加载编辑、分析、优化、玻璃替换与公差分析；工具返回带回读的结果信封而非抛错。配套技能与评审子代理（布局、像差、公差），带本地 run viewer 跟踪运行过程，参考数据层从用户自己的授权 OpticStudio 安装生成（项目仅含代码）。自述处于实验阶段，仅在 Windows + OpticStudio 2025 R1 上验证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 96 个类型化 MCP 工具通过 ZOS-API 驱动 OpticStudio，返回结果信封而非抛错
- 技能与子代理覆盖起始形式选择、玻璃选型、公差与去敏化流程
- 本地只读 run viewer 页面实时跟踪 agent 运行
- 代码分发，不含厂商数据，需用户自有授权 OpticStudio

## 适用场景

- 用 Claude Code 代理对已有镜头做优化、玻璃替换与公差分析
- 从文字需求出发由 agent 无人工值守设计镜头并复测结果
- 调试 OpticStudio 连接与 ZOS-API 许可问题

## 场景标签

 · 领域:AI 工具链/光学设计

## 证据(README 行号)

> L13: **Lens design with an AI agent.** optivibe-mcp gives a coding agent such as Claude Code typed tools for Zemax
> L25: |**Typed tools**|96 OpticStudio operations as MCP tools, each returning read-backs rather than raising|
> L55: clients, a clone install, the manual install and the reference data in detail: doc/INSTALL.md.

## 星数曲线

```mermaid
xychart-beta
    title "chuang44-tiff/optivibe-mcp 星数(近 9 点)"
    x-axis ["2026-12-10", "2026-12-16", "2026-12-19", "2026-12-20", "2026-12-27", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 22 --> 40
    line [23, 28, 30, 31, 32, 35, 36, 39, 39]
```

2026-12-10 23 → 2027-01-02 39（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `416282b340bb` · [字段定义](../../DATASET.md)*
