# virajrungta/viaduct

⭐ 26 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/virajrungta/viaduct) · [官网](https://viaduct-pcb.github.io/) · 个人维护

**给硬件开发者的 Claude Code 插件：从一句话生成可下单的 KiCad PCB 工程**

以 Claude Code 插件形式分发，通过 /viaduct:design 等命令把电路板需求推进到制造文件：先向用户确认尺寸、电源、连接器位置等约束，再选取有 JLCPCB 库存与价格的元件、从数据手册绘制原理图、布局布线（2/4/6 层，含铺铜）、运行 ERC/DRC/电气与噪声检查，最后输出 Gerber、钻孔、BOM、贴片文件与成本估算。产物是标准 KiCad 9 工程，可随时打开编辑。另有 /viaduct:review、/viaduct:fab 命令与独立 CLI kipcb。README 声明自动布线结果非最优，RF、高速信号等需人工复检；依赖 KiCad 9 与 Java 21+。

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

- 一条命令从描述生成 Gerber、BOM、贴片文件与成本估算
- 选取带 JLCPCB 实时库存与价格的元件，逐引脚核对原理图
- 输出全程为可编辑的标准 KiCad 9 工程
- 本地运行，仅在元件查询、下载布线器与获取数据手册时联网

## 适用场景

- 把一句话电路需求直接推进到可送厂的制造文件
- 让 AI 复查现有 KiCad 工程并给出修复优先级清单
- 估算 PCB 打样与元件成本后向厂商下单

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: **Describe a circuit board in plain English. Get a KiCad project you can manufacture.**
> L7: A Claude Code plugin that takes a board from idea to Gerbers: requirements, parts, schematic,
> L39: Everything is a normal **KiCad 9 project** you can open and edit at any point.

## 星数曲线

```mermaid
xychart-beta
    title "virajrungta/viaduct 星数(近 7 点)"
    x-axis ["2026-11-08", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-12", "2026-12-16"]
    y-axis "stars" 6 --> 27
    line [7, 16, 19, 21, 25, 26, 26]
```

2026-11-08 7 → 2026-12-16 26（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `9bd4b20b5760` · [字段定义](../../DATASET.md)*
