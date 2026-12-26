# Abdelhayali/CircuitPilot

⭐ 20 · JavaScript · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/Abdelhayali/CircuitPilot) · [官网](https://pcbgo.site/) · 个人维护

**AI 辅助的原理图/PCB/芯片设计工具，面向电子工程师**

CircuitPilot 是一个 AI 辅助的原理图与 PCB 编辑器：可用自然语言或手工方式描述电路，选真实元器件，运行 ERC/DRC，布线布局，导出 Gerber、BOM、贴片数据与 3D 打印外壳。附带的 ChipPilot（beta）支持从提示词生成模拟电路块与 Verilog 逻辑，经 ngspice 仿真、LibreLane（Yosys/OpenROAD）布局布线，输出含 pad ring 的整芯片 GDS。支持云端模型、本地 GGUF 模型及经 MCP 接入外部 AI 客户端；提供在线站点、Windows 安装包、Android APK 与源码运行方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自然语言驱动原理图、PCB 布局布线到制造文件导出
- ChipPilot（beta）支持模拟块与 Verilog 到整芯片 GDS，覆盖三个开放工艺
- 内置 SimPilot 电路仿真、SensorPilot 前端设计、PanelPilot 拼板等工具集
- Windows 包内置 llama.cpp 运行时支持本地 GGUF 模型，并提供模型微调工具 Trainer

## 适用场景

- 从提示词快速生成并检查一块可投产的 PCB
- 设计模拟前端电路并仿真验证增益、噪声等指标
- 在开放工艺上完成小芯片从 Verilog 到 GDS 的流程

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L3: CircuitPilot is an AI-assisted schematic and PCB editor. Describe a circuit in plain language or design it by hand, 
> L63: Set up is one click: on Windows the app installs the tools into a private WSL instance (no Docker needed); on Mac a
> L87: 2. Run **CircuitPilot.exe** on 64-bit Windows 10 or 11. The package includes the app, Node.js for MCP, and a llama.

## 星数曲线

```mermaid
xychart-beta
    title "Abdelhayali/CircuitPilot 星数(近 11 点)"
    x-axis ["2026-11-19", "2026-11-22", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-15", "2026-12-19", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 3 --> 21
    line [4, 5, 12, 15, 16, 18, 19, 20, 19, 20, 20]
```

2026-11-19 4 → 2026-12-26 20（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `3dcd667e2620` · [字段定义](../../DATASET.md)*
