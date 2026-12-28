# dongwoosuk/rhino-grasshopper-mcp

⭐ 20 · Python · MIT · 推送 2026-11-03 · [GitHub](https://github.com/dongwoosuk/rhino-grasshopper-mcp) · 个人维护

**让 AI 接入 Rhino/Grasshopper 的 MCP 服务器，含 ML 自动布局**

一个 MCP（Model Context Protocol）服务器，将 AI 能力接入 Rhino/Grasshopper 参数化设计流程。提供 Rhino 实时桥接（远程执行 Python、读取画布状态、触发求解）、.gh/.ghx 文件解析、500+ 组件检索库、GHPython/C# 脚本模板，以及基于 DBSCAN/K-means 聚类、K-NN 位置预测、模式识别与异常检测的 ML 自动布局与 AI mentoring 功能。需 Python 3.10+，从源码安装；实时控制需在 Rhino 7/8 中运行监听脚本，并需安装 Elefront 组件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- MCP 服务器接入 Claude Desktop，配置项写入 claude_desktop_config.json
- ML 自动布局：DBSCAN/K-means 聚类、K-NN 位置预测、连线交叉最小化
- Rhino Bridge 实时连接运行中的 Rhino/Grasshopper 实例，远程执行 Python
- AI mentoring 工具：性能预估、低效模式检测与替代建议、自动分组

## 适用场景

- 让 AI 自动完成 Grasshopper 中重复性的建模任务
- 对现有 Grasshopper 定义做优化审查与布局清理
- 团队内统一组件排布标准
- 学习 Grasshopper 最佳实践与替代方案

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: An MCP (Model Context Protocol) server that brings AI capabilities directly into Rhino/Grasshopper workflows, featur
> L15: - **DBSCAN clustering** for automatic component grouping
> L90: ### AI Mentoring Tools

## 星数曲线

```mermaid
xychart-beta
    title "dongwoosuk/rhino-grasshopper-mcp 星数(近 4 点)"
    x-axis ["2026-11-29", "2026-12-02", "2026-12-26", "2026-12-28"]
    y-axis "stars" 17 --> 21
    line [18, 19, 20, 20]
```

2026-11-29 18 → 2026-12-28 20（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `3f906a48177b` · [字段定义](../../DATASET.md)*
