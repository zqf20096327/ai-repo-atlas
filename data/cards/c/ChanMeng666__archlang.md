# ChanMeng666/archlang

⭐ 416 · TypeScript · MIT · 推送 2026-12-16 · [GitHub](https://github.com/ChanMeng666/archlang) · [官网](https://archlang.uk/) · 个人维护

**户型图 DSL 编译器：AI 写源码，编译出精确图纸**

ArchLang 是一个开源（MIT）的户型图领域专用语言（DSL），将 `.arch` 源文件编译为 SVG/DXF/PDF 图纸，附带 lint 与几何校验（可达性、面积计算），输出可 diff、可复现。设计上以 AI 编码代理为主要写入方：提供面向 agent 的提示词、skills 安装、MCP 服务器（本地与托管）以及 `context` 命令一次性提供语言全量上下文。限制：不含 BIM/IFC、非报建图纸、不读取图像；3D 预览由独立的 archlang-3d 包生成。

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

- `.arch` 源码编译为 SVG/DXF/PDF，同一文本逐字节复现
- 面积与可达性为计算结果，错误返回带代码与修复建议的消息
- 提供 MCP 服务器、skills 安装与 `context` 命令面向 AI agent 集成
- 同一源文件可挤出为 3D 预览（独立 archlang-3d 包）

## 适用场景

- 用自然语言简报让编码代理生成户型平面图
- 以文本方式版本化管理与 diff 户型设计
- 修改单个数字后验证图纸其余部分未变动

## 场景标签

`提示工程` `代码生成` · 领域:Agent 开发

## 证据(README 行号)

> L5: ArchLang is an open-source (MIT) DSL for floor plans that compiles `.arch` source to SVG/DXF/PDF with linting and ge
> L9: A coding agent writes ArchLang source from a brief. ArchLang compiles it into a dimensioned three-room studio plan a
> L74: This page is all a person needs. Everything else is written for agents: clone the repo and point yours at `AGENTS.m

## 星数曲线

```mermaid
xychart-beta
    title "ChanMeng666/archlang 星数(近 23 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 49 --> 439
    line [81, 83, 86, 88, 89, 90, 91, 92, 95, 96, 101, 116, 154, 286, 302, 312, 323, 382, 392, 396, 398, 399, 407]
```

2026-11-17 81 → 2026-12-16 407（+326）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `e4b4ef91bc57` · [字段定义](../../DATASET.md)*
