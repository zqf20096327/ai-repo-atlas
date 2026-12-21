# chuang44-tiff/optivibe-mcp

⭐ 31 · Python · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/chuang44-tiff/optivibe-mcp) · [官网](https://github.com/chuang44-tiff/optivibe-mcp/blob/main/demos/demo-0-2-8/README.md) · 个人维护

**让 AI agent 通过 MCP 驱动 Zemax OpticStudio 做镜头设计**

以 MCP server、Claude Code 插件与 skills 三种形式提供：96 个类型化工具经 ZOS-API 驱动 OpticStudio，覆盖镜头加载编辑、分析、优化、玻璃替换试验与公差分配，每个工具返回读回结果而非抛错。附带 reviewer 子代理、运行查看器本地页面与无引擎可用的参考数据层。仅随附代码，玻璃目录等供应商数据需用户从自有许可的 OpticStudio 安装生成；实验性质，仅在 Windows 上对 OpticStudio 2025 R1 验证过。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 96 个 MCP 类型化工具经 ZOS-API 驱动 OpticStudio，返回读回结果而非抛错
- skills 与子代理覆盖优化循环、玻璃选择、公差去敏感与消热设计
- 运行查看器本地只读页面实时展示 lens 草图、保存的候选与评审
- 参考层（operand 与玻璃查找、手动搜索）无需引擎即可工作

## 适用场景

- 让 Claude Code 等编程 agent 代替我跑 OpticStudio 的优化与公差流程
- 无人值守运行镜头设计任务并回放审查 agent 的每步操作
- 为已完成的镜头寻找玻璃替代方案并对比像质
- 对成品镜头做温度范围内的消热分析与优化

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L13: **Lens design with an AI agent.** optivibe-mcp gives a coding agent such as Claude Code typed tools for Zemax
> L25: |**Typed tools**|96 OpticStudio operations as MCP tools, each returning read-backs rather than raising|
> L54: folder: clone it and run Claude Code from the clone, or install the plugin (below), which carries them. Other MCP

## 星数曲线

```mermaid
xychart-beta
    title "chuang44-tiff/optivibe-mcp 星数(近 5 点)"
    x-axis ["2026-12-10", "2026-12-16", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 22 --> 32
    line [23, 28, 30, 31, 31]
```

2026-12-10 23 → 2026-12-21 31（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `d9ff8ef68307` · [字段定义](../../DATASET.md)*
