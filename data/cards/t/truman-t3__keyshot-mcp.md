# truman-t3/keyshot-mcp

⭐ 35 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/truman-t3/keyshot-mcp) · 个人维护 · 中文 README

**让 AI Agent 通过 MCP 控制本地 KeyShot 完成产品渲染**

一个 TypeScript 编写的 MCP 服务器，通过 KeyShot 无头脚本（keyshot_headless.exe）在本地驱动 KeyShot Studio：提供 28 个工具，覆盖模型导入、材质与 CMF 预设应用、相机与环境调整、场景副本保存、预览渲染、批量渲染与渲染队列。渲染在本机完成，输出目录默认受环境变量约束，文件默认防覆盖。需要 Node.js 20+、一个 MCP 客户端和持有许可证的本地 KeyShot 安装，README 标注在 Windows 11 + KeyShot 14.1 上测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 28 个 MCP 工具，覆盖导入、材质、相机、环境与渲染全流程
- 渲染在本地 KeyShot 完成，输出目录默认限制且文件默认防覆盖
- 预览先行工作流：材质/机位改动先出预览，确认后再出图
- 支持场景指纹同步，保存后同步最新 .bip 并跳过重复渲染

## 适用场景

- 工业设计/产品设计流程中让 Agent 代为调整材质并出渲染图
- 对同一对象批量对比多种材质与多个机位的成品效果
- 在 KeyShot 中保存场景后继续让 Agent 同步并预览副本

## 场景标签

 · 领域:3D 渲染/设计工具链

## 证据(README 行号)

> L3:  Product rendering in KeyShot, guided by your AI agent.
> L15:  28 MCP tools
> L77: You'll need Node.js 20+, an MCP client and a licensed local installation of KeyShot

## 星数曲线

```mermaid
xychart-beta
    title "truman-t3/keyshot-mcp 星数(近 5 点)"
    x-axis ["2026-11-25", "2026-11-27", "2026-12-17", "2026-12-22", "2026-12-24"]
    y-axis "stars" 31 --> 36
    line [32, 33, 34, 35, 35]
```

2026-11-25 32 → 2026-12-24 35（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `d6844949293a` · [字段定义](../../DATASET.md)*
