# virajrungta/viaduct

⭐ 27 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/virajrungta/viaduct) · [官网](https://viaduct-pcb.github.io/) · 个人维护

**给电子爱好者的 Claude Code 插件：一句话生成可下单的 KiCad PCB 工程**

作为 Claude Code 插件运行，将自然语言描述的电路板需求推进到可制造的 Gerber 文件：流程覆盖需求询问、真实选型（带 JLCPCB 库存与价格）、按芯片手册绘制原理图、布局、2/4/6 层布线（含地铜）以及 ERC/DRC/电气与噪声检查。产出的 KiCad 9 工程可随时打开编辑。提供 design/review/inquiry/fab 四个命令与 circuit-reviewer 子代理。依赖 KiCad 9 与 Java 21+，布线用 Freerouting。README 标明开关稳压器、射频、高速信号需人工复核，下单前须自行审查设计。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一句话描述到 Gerber/BOM/贴片文件的全流程命令（/viaduct:design 与 /viaduct:fab）
- 选型带 JLCPCB 与 EasyEDA 部件 API 的实时库存与价格查询
- 本地运行的 kipcb 引擎（Java 自动布线）可独立于插件单独使用
- circuit-reviewer 子代理提供独立的电路复审意见

## 适用场景

- 为 ESP32/RP2040/ATmega 类简单板卡从想法直接生成可下单的 PCB 工程
- 对已有 KiCad 工程获取优先级排序的修复清单
- 向制造商下单前生成 Gerbers、钻孔、BOM 与贴片文件并估算成本

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: **Describe a circuit board in plain English. Get a KiCad project you can manufacture.**
> L7: A Claude Code plugin that takes a board from idea to Gerbers: requirements, parts, schematic,
> L39: Everything is a normal **KiCad 9 project** you can open and edit at any point.

## 星数曲线

```mermaid
xychart-beta
    title "virajrungta/viaduct 星数(近 8 点)"
    x-axis ["2026-11-08", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-12", "2026-12-20", "2026-12-21"]
    y-axis "stars" 5 --> 29
    line [7, 16, 19, 21, 25, 26, 27, 27]
```

2026-11-08 7 → 2026-12-21 27（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `c49ea632c405` · [字段定义](../../DATASET.md)*
