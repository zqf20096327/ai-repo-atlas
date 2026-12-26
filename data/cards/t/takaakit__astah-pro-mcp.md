# takaakit/astah-pro-mcp

⭐ 27 · Java · 推送 2026-12-16 · [GitHub](https://github.com/takaakit/astah-pro-mcp) · 个人维护

**Astah Pro 的 MCP 插件，让 AI 代理进行 UML 建模**

Astah Professional（UML 建模工具）的本地 MCP 服务器插件，使 AI 代理能设计系统并建为 UML 模型、解释模型、在模型与源码间互相生成、从手绘草图创建 UML 图。支持类图、时序图、活动图、状态机图等 10 种图类型。安装方式为将插件 JAR 放入 Astah 并重启；要求 Astah Pro v12.0+ 与同机运行的 AI 代理，并需持有有效 Astah 许可证。项目处于实验阶段，README 提示机密数据共享风险、建议 Git 备份、并指出部分模型信息需直接用 Astah GUI 操作。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 两种工具调用模式：程序化（端口 8888，75 工具）与直接（端口 18888，382 工具）
- 支持 10 种图类型，含 ER/通信图仅查询
- 提供 Claude Code、Antigravity、Codex、Kiro 等代理的配置示例
- 插件以 JAR 文件形式安装到 Astah

## 适用场景

- 用 Claude Code 等代理在 Astah 中设计系统并绘制 UML 图
- 让 AI 解释现有 UML 模型或与源码互转
- 从手绘草图生成 UML 图

## 场景标签

 · 领域:软件工程/建模工具

## 证据(README 行号)

> L1: # Astah Pro MCP: Enabling AI-Powered UML Modeling
> L3: A local MCP server plugin for Astah Professional, a UML modeling tool, that enables AI agents to:
> L214: ### Experimental Status

## 星数曲线

```mermaid
xychart-beta
    title "takaakit/astah-pro-mcp 星数(近 5 点)"
    x-axis ["2026-11-27", "2026-11-29", "2026-12-19", "2026-12-25", "2026-12-26"]
    y-axis "stars" 23 --> 28
    line [24, 25, 26, 27, 27]
```

2026-11-27 24 → 2026-12-26 27（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `e7e8906d210c` · [字段定义](../../DATASET.md)*
