# akiselev/datasheet-cli

⭐ 32 · Rust · GPL-3.0 · 推送 2026-11-28 · [GitHub](https://github.com/akiselev/datasheet-cli) · 个人维护

**面向 LLM agent 与硬件工程师的元器件数据手册提取 CLI**

Rust 编写的命令行工具：将 PDF 数据手册上传至 Gemini 的视觉能力，抽取引脚配置、封装尺寸、电气规格、供电要求、高速布线约束、应用电路网表等结构化 JSON，输出可接入 CAD 工具与文档流水线。同时集成 Mouser、DigiKey、JLCPCB/LCSC、SnapEDA 的元器件搜索、数据手册下载、库存与价格查询。依赖 Google AI Studio API key；PDF 结果缓存 48 小时；二进制发布暂未提供，需从源码编译（Rust 1.95+）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 12 种抽取任务（pinout/footprint/characteristics/power/high-speed/application-circuit/custom 等）输出结构化 JSON
- 集成 Mouser/DigiKey/JLCPCB/SnapEDA 的搜索、下载、库存与定价查询
- SnapEDA 路径返回精确 CAD 坐标（非 LLM 解读），支持 altium/eagle/kicad 下载格式
- 抽取附带防幻觉机制：验证数据、缺失值显式标注 null

## 适用场景

- PCB 设计中快速提取芯片引脚表生成原理图符号
- 批量抽取多款器件的电气参数做对比
- 为 LLM agent 提供元器件数据的结构化接口
- 从数据手册中裁剪封装图导出 PNG

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L3: A command-line tool that extracts structured data from PDF datasheets using LLMs. Point it at a datasheet, get back 
> L16: Datasheets are the lifeblood of hardware design, but they're trapped in PDFs that were designed for humans to read,
> L68: 1. Get a Google AI Studio API key (free tier works)

## 星数曲线

```mermaid
xychart-beta
    title "akiselev/datasheet-cli 星数(近 3 点)"
    x-axis ["2026-11-13", "2026-11-26", "2026-12-12"]
    y-axis "stars" 30 --> 33
    line [31, 32, 32]
```

2026-11-13 31 → 2026-12-12 32（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `1e714795b724` · [字段定义](../../DATASET.md)*
