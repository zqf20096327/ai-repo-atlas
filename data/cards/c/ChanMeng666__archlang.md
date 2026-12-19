# ChanMeng666/archlang

⭐ 443 · TypeScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/ChanMeng666/archlang) · [官网](https://archlang.uk/) · 个人维护

**让编码 Agent 用 DSL 生成带尺寸的户型图（SVG/DXF/PDF）**

ArchLang 是一个户型平面图的领域专用语言与编译器（MIT）：`.arch` 源文件经编译输出 SVG、PNG、DXF、PDF，附带 lint、几何校验（房间可达性、面积计算）与带错误码的修复提示，结果可 diff、可复现。面向建筑师/开发者与编码 Agent：官方提供 npm CLI、MCP 服务器、VS Code 扩展、浏览器 Playground 与 ChatGPT 应用接入；同一源文件可由独立的 archlang-3d 包生成 3D 预览。限制：核心仅限平面图，无 BIM/IFC，不读图像，不作为报建图纸。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- .arch 源码编译为 SVG/PNG/DXF/PDF，输出逐字节确定
- 几何校验：面积计算与房间可达性检查，错误带错误码与 AI 可应用的修复
- 提供 MCP 服务器与 agent 技能（AGENTS.md/context 命令）供编码 Agent 调用
- 发布带 SLSA v1 来源证明与 npm provenance

## 适用场景

- 让 Claude Code 等 Agent 按需求描述直接写出户型平面图
- 在 Playground 里改一个数字看图纸联动变化
- 需要可 diff、可复现的平面图版本管理流程

## 场景标签

 · 领域:建筑设计/开发者工具

## 证据(README 行号)

> L5: ArchLang is an open-source (MIT) DSL for floor plans that compiles `.arch` source to SVG/DXF/PDF with linting and ge
> L87: |@chanmeng666/archlang-mcp|An MCP server, so an AI client can write, compile, check and fix plans.|`claude mcp add 
> L105: This page is all a person needs. Everything else is written for agents: clone the repo and point yours at `AGENTS.

## 星数曲线

```mermaid
xychart-beta
    title "ChanMeng666/archlang 星数(近 23 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 53 --> 478
    line [88, 89, 90, 91, 92, 95, 96, 101, 116, 154, 286, 302, 312, 323, 382, 392, 396, 398, 399, 407, 416, 428, 443]
```

2026-11-20 88 → 2026-12-19 443（+355）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `1fa1c090cd12` · [字段定义](../../DATASET.md)*
