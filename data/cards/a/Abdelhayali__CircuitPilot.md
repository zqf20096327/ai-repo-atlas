# Abdelhayali/CircuitPilot

⭐ 20 · JavaScript · NOASSERTION · 推送 2026-12-26 · [GitHub](https://github.com/Abdelhayali/CircuitPilot) · [官网](https://pcbgo.site/) · 个人维护

**AI 辅助的电路原理图与 PCB/芯片设计工具**

AI 辅助的电路设计编辑器：用自然语言或手动完成原理图、PCB 布局布线、DRC/ERC、3D 外壳与制造文件导出（Gerber、BOM、贴片数据）。附带 ChipPilot（beta）做芯片设计，从模拟电路与 Verilog 到完整 GDS，支持 SkyWater 130nm 等三个开源工艺及自定义工艺，底层调用 ngspice、Icarus Verilog、LibreLane（Yosys/OpenROAD）等工具。Windows 一键安装（内置 WSL + llama.cpp），Mac/Linux 用 Docker，也可浏览器在线使用或源码运行。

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

- 原理图编辑、自动/手动布线、ERC/DRC 到 Gerber/BOM 导出的完整 PCB 流程
- ChipPilot 支持模拟+数字芯片设计至全芯片 GDS（含 pad ring/seal ring）
- AI Copilot 提供 Agent 编辑/Ask 审查/Plan 起草，并支持 MCP 客户端接入
- Windows 包内置 llama.cpp 运行时，可加载 GGUF 本地模型

## 适用场景

- 从提示词生成 ESP32 板级设计并导出制造文件
- 在开源 PDK 上做模拟模块与 Verilog 到 GDS 的芯片设计
- 为电路板生成 3D 打印外壳与产品数据表

## 场景标签

 · 领域:电子设计自动化（EDA）/硬件设计

## 证据(README 行号)

> L3: CircuitPilot is an AI-assisted schematic and PCB editor. Describe a circuit in plain language or design it by hand, 
> L5: **New: ChipPilot (beta)**: design chips too. Analog blocks and Verilog logic from a prompt, simulated, laid out and 
> L62: |AI assistant|Writes the netlist, Verilog and tests from a prompt, sizes the circuit until the targets pass, and fi

## 星数曲线

```mermaid
xychart-beta
    title "Abdelhayali/CircuitPilot 星数(近 11 点)"
    x-axis ["2026-11-20", "2026-11-22", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-15", "2026-12-19", "2026-12-24", "2026-12-25", "2026-12-27"]
    y-axis "stars" 3 --> 21
    line [4, 5, 12, 15, 16, 18, 19, 20, 19, 20, 20]
```

2026-11-20 4 → 2026-12-27 20（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `9aa2feb82424` · [字段定义](../../DATASET.md)*
