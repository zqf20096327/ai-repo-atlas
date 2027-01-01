# Pat2704/openfoam-gui

⭐ 13 · TypeScript · MIT · 推送 2026-11-24 · [GitHub](https://github.com/Pat2704/openfoam-gui) · [官网](https://github.com/Pat2704/openfoam-gui/releases/latest) · 个人维护

**在 Windows 上通过 WSL2 图形化运行 OpenFOAM CFD 的桌面工具**

Electron 打包的单文件桌面 GUI，用于在 Windows 10/11 的 WSL2 Ubuntu 内运行 OpenFOAM CFD 仿真：提供案例浏览与容器分组、模板向导建案例、文件编辑器、命令执行与后台 Allrun、残差监测、网格 3D 查看、后处理数据绘图、内嵌 ParaView 工作台与视频导出。内置三个 AI 辅助：FOAMy 对话式副驾驶读取案例文件并提出可一键应用的修改，Claude 与 Codex 代理可直接代为读写和运行案例，分别依赖各自的订阅与 API key，均为可选。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 免安装便携 exe，无安装器、不写注册表，Node.js 内置
- 自动检测 WSL 内多版本 OpenFOAM 并可切换
- 内嵌 pvpython 后台的 ParaView 工作台与 MP4/OGV 视频导出
- FOAMy 副阅读案例文件并提出可一键应用的编辑

## 适用场景

- 在 Windows 上图形化管理与运行 OpenFOAM 案例
- 用模板向导快速创建腔体、管道、翼型等算例
- 实时查看残差曲线并导出后处理图表与视频
- 让 AI 副驾驶或代理代为修改和运行案例字典

## 场景标签

 · 领域:工程仿真/CFD 工具

## 证据(README 行号)

> L7: A desktop GUI for running **OPENFOAM®** CFD simulations inside **WSL2 (Ubuntu)**
> L8: on Windows, with three AI helpers built in: **FOAMy**, a copilot that proposes
> L205: - **FOAMy** — a chat copilot that reads your case files and proposes edits you

## 星数曲线

```mermaid
xychart-beta
    title "Pat2704/openfoam-gui 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-14", "2027-01-01"]
    y-axis "stars" 11 --> 14
    line [12, 13, 13]
```

2026-12-03 12 → 2027-01-01 13（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `8c2961a4df26` · [字段定义](../../DATASET.md)*
