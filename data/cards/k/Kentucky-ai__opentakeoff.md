# Kentucky-ai/opentakeoff

⭐ 1,096 · Python · NOASSERTION · 推送 2026-12-09 · [GitHub](https://github.com/Kentucky-ai/opentakeoff) · [官网](https://kentucky-ai.com) · 组织维护

**给建筑投标人的本地算量估价工具，AI 可选读图**

在本地电脑运行的建筑工程算量、估价与投标软件：覆盖校准比例测量、公司价目与人工费导入、估算、备选方案、标书（XLSX/PDF）与投标看板等全流程。AI 部分按需付费：从 Kentucky AI 市场添加读图模型（墙、门、窗等），识别结果以建议形式呈现、用户确认后才计数；还可通过 MCP 服务器把引擎暴露给 Claude Code 等 AI agent，188 个工具受同套审查机制约束。Windows/macOS/Linux 提供安装包，也可从 Python 3.12 + Node 20+ 源码运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 墙/门/窗等读图模型，识别结果作为建议、保留前不计入
- MCP 服务器将 188 个工具开放给外部 AI agent，改动需应用内审批
- 免费层含全部手动量算与估价投标导出，数据保留在本机
- 多语言界面（英语/西语/法语）与实时协作

## 适用场景

- 投标前对图纸做电气、地面、暖通、骨架墙的算量
- 把测量量直接流转为估算与标书，不重复录入
- 用自己的 AI agent 走 MCP 自动放置构件并逐条审查
- 从邮箱投标邀请一键开新项目并跟踪中标记录

## 场景标签

 · 领域:建筑工程/AEC

## 证据(README 行号)

> L31: fixtures, on which sheet, at what scale. OpenTakeoff does that job, and the estimate that follows it, on your own
> L172: - opening plans and images, and every manual tool (measure, count, conditions, markups, scale);
> L129: OpenTakeoff's MCP server connects **Claude Code, Codex, Cursor, Claude Desktop, ChatGPT** or any MCP client to the

## 星数曲线

```mermaid
xychart-beta
    title "Kentucky-ai/opentakeoff 星数(近 25 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 770 --> 1125
    line [799, 806, 809, 823, 854, 859, 864, 869, 872, 877, 883, 905, 913, 924, 936, 946, 960, 979, 992, 1000, 1011, 1041, 1066, 1096, 1096]
```

2026-11-12 799 → 2026-12-11 1,096（+297）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `1c08ce03fc60` · [字段定义](../../DATASET.md)*
