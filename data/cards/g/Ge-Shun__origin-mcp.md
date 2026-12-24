# Ge-Shun/origin-mcp

⭐ 193 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/Ge-Shun/origin-mcp) · [官网](https://ge-shun.github.io/origin-mcp/) · 个人维护 · 中文 README

**让 AI 助手通过 MCP 自动化控制 Origin/OriginPro**

本地 MCP 服务器，让 AI 助手在 Windows 上控制 Origin/OriginPro 进行数据与图像处理。Origin 内运行经过认证的本地桥接程序，使自动化保持在 UI 线程。功能包括导入/编辑/导出工作表、矩阵、图像数据，创建二维/三维/等高线/统计绘图，运行拟合、信号处理、批处理工作流，以及管理项目、模板与分析操作。依赖已授权的 Origin 安装（当前目标 Origin 2026/2026b，使用其内置 Python），需 Python 3.10+。项目仍处测试阶段。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 工作表/矩阵/图像数据的导入、编辑、转换与导出
- 2D/3D/等高线/统计/专业绘图创建与调整
- 拟合、信号处理、统计、Peak Analyzer 与批处理工作流
- 桥接仅监听 127.0.0.1，带会话令牌认证与文件访问根目录限制

## 适用场景

- 通过 Claude 等 AI 客户端用自然语言驱动 Origin 出图与分析
- 批量自动化 Origin 数据处理与期刊尺寸 PNG 导出
- 为团队沉淀可复用的 Origin 模板与分析操作

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L13: `origin-mcp` is a local Model Context Protocol (MCP) server that lets AI
> L14: assistants control Origin/OriginPro on Windows. An authenticated local bridge

## 星数曲线

```mermaid
xychart-beta
    title "Ge-Shun/origin-mcp 星数(近 18 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-07", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-23", "2026-12-24"]
    y-axis "stars" 162 --> 195
    line [164, 166, 167, 170, 171, 172, 174, 175, 178, 181, 182, 184, 185, 187, 188, 189, 192, 193]
```

2026-11-25 164 → 2026-12-24 193（+29）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `af2396d601cf` · [字段定义](../../DATASET.md)*
