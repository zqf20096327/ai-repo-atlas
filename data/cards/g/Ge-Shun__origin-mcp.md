# Ge-Shun/origin-mcp

⭐ 194 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/Ge-Shun/origin-mcp) · [官网](https://ge-shun.github.io/origin-mcp/) · 个人维护 · 中文 README

**MCP 服务器：让 AI 助手在 Windows 上自动化操作 Origin/OriginPro**

本地运行的 Model Context Protocol 服务器，使 AI 助手能够控制 Windows 上的 Origin/OriginPro，用于工作表/矩阵/图像数据的导入、编辑、转换与导出，创建 2D/3D/等高线/统计绘图，并执行拟合、信号处理、统计分析与批量工作流。机制上依赖运行在 Origin 内部的经认证本地 bridge，使自动化保持在 Origin UI 线程。前提条件：Windows、持有许可的 Origin/OriginPro 2026 系列安装、Python 3.10+。项目自述仍处于测试阶段。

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

- 提供 MCP 服务器对接 AI 助手，控制 Origin/OriginPro
- 覆盖数据导入导出、多种绘图类型与拟合/信号处理/统计分析
- bridge 仅监听 127.0.0.1，默认使用每会话 token 认证
- 提供 status/doctor 诊断命令，支持 --json 输出

## 适用场景

- 用 AI 助手生成 Nature 风格的 2D/3D/等高线图
- 通过对话执行拟合与信号处理等批量分析流程
- 导出 89/183 mm 期刊规格 PNG 图片

## 场景标签

 · 领域:科研数据可视化/办公自动化

## 证据(README 行号)

> L14: `origin-mcp` is a local Model Context Protocol (MCP) server that lets AI
> L29: You need Windows, a licensed Origin/OriginPro installation, and Python 3.10+
> L30: for the MCP server. Origin 2026/2026b is the current target family; the bridge

## 星数曲线

```mermaid
xychart-beta
    title "Ge-Shun/origin-mcp 星数(近 18 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-07", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 165 --> 196
    line [167, 170, 171, 172, 174, 175, 178, 181, 182, 184, 185, 187, 188, 189, 192, 193, 194, 194]
```

2026-11-27 167 → 2026-12-26 194（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `e43d7b8ab356` · [字段定义](../../DATASET.md)*
