# virajrungta/viaduct

⭐ 27 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/virajrungta/viaduct) · [官网](https://viaduct-pcb.github.io/) · 个人维护

**面向硬件开发者的 Claude Code 插件：从一句话生成可下单的 KiCad PCB 项目**

以 Claude Code 插件形式运行的 PCB 设计工具，覆盖从需求到制造的流程：向用户提问确认规格、选取带 JLCPCB 实时库存与价格的元件、依数据手册绘制原理图、布局布线（2/4/6 层，含地铜与自动布线器 Freerouting），并运行 ERC、KiCad DRC 与自带的 Viaduct DRC 检查，最终生成 Gerber、钻孔、BOM、贴片文件与成本估算。输出为标准 KiCad 9 项目，可随时手动打开编辑。本地运行，仅元件查询、布线器下载与数据手册获取时联网。README 声明开关电源、RF、 controlled impedance 等场景需人工审查。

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

- 一条命令完成需求确认→选料→原理图→布局→布线→DRC→制造文件
- 元件选型带 JLCPCB 实时库存与价格，输出标准 KiCad 9 工程
- 自带 Viaduct DRC 检查电源线宽、去耦、晶振、地平面与噪声
- 提供 review/inquiry/fab 等子命令与 circuit-reviewer 子代理

## 适用场景

- 用一句话快速生成可送厂打样的简单电路板
- 让 Claude 审查已有 KiCad 项目并给出修改清单
- 生成 Gerber/BOM/贴片文件并获取下单核对清单

## 场景标签

 · 领域:电子设计自动化/硬件开发工具

## 证据(README 行号)

> L7: A Claude Code plugin that takes a board from idea to Gerbers: requirements, parts, schematic,
> L30: Claude then:
> L36: 5. **Routes it** (2, 4 or 6 layers) with ground pours, then runs ERC, KiCad DRC and Viaduct DRC, its own checks for

## 星数曲线

```mermaid
xychart-beta
    title "virajrungta/viaduct 星数(近 8 点)"
    x-axis ["2026-11-08", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-12", "2026-12-20", "2026-12-23"]
    y-axis "stars" 5 --> 29
    line [7, 16, 19, 21, 25, 26, 27, 27]
```

2026-11-08 7 → 2026-12-23 27（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `6d02e2370a80` · [字段定义](../../DATASET.md)*
