# virajrungta/viaduct

⭐ 26 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/virajrungta/viaduct) · [官网](https://viaduct-pcb.github.io/) · 个人维护

**Claude Code 插件：自然语言描述即生成可下单的 KiCad PCB 工程**

面向 Claude Code 的 PCB 设计插件，用 kipcb CLI 引擎驱动完整流程：根据一句话需求生成 KiCad 9 工程，覆盖选料（带 JLCPCB 实时库存价格）、读数据手册画原理图、布局布线（2/4/6 层，autorouter 下载自 Freerouting）及 ERC/DRC/自研 Viaduct DRC 检查，输出 Gerbers、BOM、贴片文件与成本估算。提供 design/review/inquiry/fab 四个命令与 circuit-reviewer 子代理。作者声明开关稳压器、RF、高速信号需人工复核，下单前必须人工审查。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四命令工作流：design 全流程、review 项目审查、inquiry 问答、fab 制造文件输出
- 18 种板型模板，训练自 1,700+ 真实开源板（尺寸、层叠、检查项）
- 以 KiCad 9 原生工程交付，任意阶段可打开编辑
- 本地运行，仅器件查询、路由器下载与数据手册获取需联网

## 适用场景

- 用一句话把 ESP32-C3、键盘、Pi HAT 等想法直接变成可下单的板子
- 让 AI 审查现有 KiCad 工程并给出修复清单
- 生成 Gerbers/BOM/贴片文件并核对 JLCPCB 库存与成本

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L7: A Claude Code plugin that takes a board from idea to Gerbers: requirements, parts, schematic,
> L33: 2. **Starts from a board template**: 18 board types (keyboard, dev board, USB-C adapter, charger, power supply, mot

## 星数曲线

```mermaid
xychart-beta
    title "virajrungta/viaduct 星数(近 9 点)"
    x-axis ["2026-11-08", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-12", "2026-12-20", "2026-12-24", "2026-12-25"]
    y-axis "stars" 5 --> 29
    line [7, 16, 19, 21, 25, 26, 27, 26, 26]
```

2026-11-08 7 → 2026-12-25 26（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `caf8f25e3b73` · [字段定义](../../DATASET.md)*
