# chuang44-tiff/optivibe-mcp

⭐ 28 · Python · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/chuang44-tiff/optivibe-mcp) · [官网](https://github.com/chuang44-tiff/optivibe-mcp/blob/main/demos/demo-0-2-8/README.md) · 个人维护 · 中文 README

**让 AI agent 通过 ZOS-API 驱动 Zemax OpticStudio 做镜头设计的 MCP 服务器**

为 Claude Code 等 coding agent 提供 96 个类型化的 OpticStudio MCP 工具（加载/编辑镜头、分析、优化、玻璃替换试算、公差），每个工具返回读回值的结果封套而非抛错；附带技能（优化循环、消色差玻璃选择、公差去敏、热分析）与审查子代理，以及一个本地只读 run viewer 页面展示运行过程。仅提供代码，玻璃目录等厂商数据需用户用自己的 OpticStudio 许可生成；实验性项目，仅在 Windows、OpticStudio 2025 R1 上验证过。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 96 个 MCP 工具覆盖镜头加载、分析、优化、玻璃选择与公差，均返回结果封套与读回值
- Skills 与 reviewer 子代理承接从初始形式到玻璃选择、公差设计全流程
- optivibe-build-data 从用户自己的 OpticStudio 安装生成参考数据，仓库本身不含厂商数据
- 提供 run viewer 本地只读页面，跟踪 agent 的保存候选、审查与调用

## 适用场景

- 让 agent 无人工值守地重构并优化显微镜物镜等镜头设计
- 为已定型的镜头做玻璃选择与公差去敏，提高实际加工良率
- 在温度范围内做消热差设计与离焦行程分析
- 批量评测并排序一组镜头设计文件

## 场景标签

 · 领域:光学设计/工程仿真工具

## 证据(README 行号)

> L5: **Lens design with an AI agent.** optivibe-mcp gives a coding agent such as Claude Code typed tools for Zemax
> L16: |**Typed tools**|96 OpticStudio operations as MCP tools, each returning read-backs rather than raising|
> L77: - **96 typed tools** drive OpticStudio over the ZOS-API: load and edit lenses, analyse, optimize, trial glass swaps

## 星数曲线

```mermaid
xychart-beta
    title "chuang44-tiff/optivibe-mcp 星数(近 3 点)"
    x-axis ["2026-12-10", "2026-12-16", "2026-12-17"]
    y-axis "stars" 22 --> 29
    line [23, 28, 28]
```

2026-12-10 23 → 2026-12-17 28（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `6da5eb3bf984` · [字段定义](../../DATASET.md)*
