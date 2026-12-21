# Abdelhayali/CircuitPilot

⭐ 20 · JavaScript · NOASSERTION · 推送 2026-12-20 · [GitHub](https://github.com/Abdelhayali/CircuitPilot) · [官网](https://pcbgo.site/) · 个人维护

**AI 辅助的电路原理图、PCB 布线与芯片设计编辑器**

CircuitPilot 是一个 AI 辅助的原理图与 PCB 编辑器：可用自然语言描述电路或手动设计，提供多页原理图与 ERC、基于规则的自动布线与 DRC、3D 外壳设计与 Gerber/BOM/贴片等制造导出，并可导入导出 EasyEDA/KiCad 格式。内置 SimPilot/PowerPilot/CostPilot 等工具，ChipPilot（beta）从提示生成模拟模块与 Verilog 逻辑直至完整芯片 GDS。支持云端模型、本地 GGUF 模型与 MCP 外部客户端；Windows 安装包、网页版、Android APK 与源码运行四种方式，项目本地存储并可经 GitHub 同步。源码以 PolyForm Strict 许可发布，商业使用需另行联系。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI Copilot 提供 Agent/Ask/Plan 三种模式，支持云模型、本地模型与 MCP 客户端接入
- ChipPilot（beta）从提示到含 pad ring 的完整芯片 GDS（IHP SG13G2 130nm）
- 自带微调的本地模型 CircuitPilot-4B 及 14 任务 PCB Bench 评测结果
- Windows 安装包内置 llama.cpp 运行时；网页版、Android APK、源码运行均可

## 适用场景

- 用自然语言生成原理图并完成 PCB 自动布线
- 设计可 3D 打印外壳并导出 Gerber/BOM 制造文件
- 用 ChipPilot 从提示生成模拟模块与 Verilog 到芯片版图
- 在受 NDA 保护的工艺下使用本地模型做芯片设计

## 场景标签

 · 领域:电子设计自动化/芯片设计

## 证据(README 行号)

> L3: CircuitPilot is an AI-assisted schematic and PCB editor. Describe a circuit in plain language or design it by hand, 
> L15: |AI Copilot|Use **Agent** to edit, **Ask** to review, or **Plan** to draft a design before applying it. Connect a c
> L67: Open **pcbgo.site**, then choose **Connect AI** to use a supported provider or the shared AI where available. You c

## 星数曲线

```mermaid
xychart-beta
    title "Abdelhayali/CircuitPilot 星数(近 11 点)"
    x-axis ["2026-11-14", "2026-11-15", "2026-11-16", "2026-11-22", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-15", "2026-12-19", "2026-12-21"]
    y-axis "stars" 3 --> 21
    line [4, 5, 4, 5, 12, 15, 16, 18, 19, 20, 20]
```

2026-11-14 4 → 2026-12-21 20（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `84b8ee29bc3a` · [字段定义](../../DATASET.md)*
