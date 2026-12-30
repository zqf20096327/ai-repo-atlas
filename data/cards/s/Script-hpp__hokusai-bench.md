# Script-hpp/hokusai-bench

⭐ 5 · Python · MIT · 推送 2026-12-28 · [GitHub](https://github.com/Script-hpp/hokusai-bench) · 个人维护

**面向个人用户的本地 LLM 基准测试与使用桌面应用**

Windows/macOS/Linux 桌面应用，在本机以 llama.cpp 运行 GGUF 模型，无需账号与云端。包含四个模块：Darwin 在用户机器上竞速模型并自动选择版本与显存/内存分配；Kepler 以统一任务（速度、逻辑、代码、工具调用、SVG、像素画、3D 场景）评分模型；Volta 是操作本地文件夹的编码 agent，支持计划、Hooks、Skills 与 MCP；Euler 从一句话生成 Blender 3D 物体。安装包未签名，需 10-55 GB 磁盘空间。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Darwin 在用户本机竞速模型并自动挑选版本与显卡/内存分配
- Kepler 基准测试代码评分：速度、逻辑、代码、工具调用、SVG、像素画、3D 场景
- Volta 编码 agent：步骤地图、单步撤销、计划模式、MCP 连接
- 无遥测，模型与结果全部留在本机

## 适用场景

- 挑选适合自己电脑内存和显卡的本地 LLM
- 在本机对比多个模型在代码、绘图、3D 任务上的表现
- 用本地模型在自己的项目文件夹里做编码任务
- 从一句话生成并迭代修改 Blender 3D 物体

## 场景标签

`编码 Agent` `模型评测` · 领域:编码与开发

## 证据(README 行号)

> L18: Hokusai is a free, open-source desktop app for Windows, macOS and Linux. It runs AI models (GGUF files, with llama.
> L21: - **Compare:** Kepler gives every model the same tasks: speed, logic, code, tool use, SVG icons, pixel art and 3D s

## 星数曲线

```mermaid
xychart-beta
    title "Script-hpp/hokusai-bench 星数(近 2 点)"
    x-axis ["2026-12-26", "2026-12-30"]
    y-axis "stars" 4 --> 6
    line [5, 5]
```

2026-12-26 5 → 2026-12-30 5（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `d9275ca889c1` · [字段定义](../../DATASET.md)*
