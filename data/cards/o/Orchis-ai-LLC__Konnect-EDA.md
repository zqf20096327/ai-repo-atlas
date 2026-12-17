# Orchis-ai-LLC/Konnect-EDA

⭐ 292 · NOASSERTION · 推送 2026-12-07 · [GitHub](https://github.com/Orchis-ai-LLC/Konnect-EDA) · [官网](https://konnect-eda.orchis.ai) · 组织维护

**让 AI 助手通过 MCP 直接设计 KiCad PCB 的闭源插件**

Konnect-EDA 是面向 KiCad 10 的原生插件（单一 Rust 二进制），通过 MCP 协议让 Claude、Codex 等 AI 助手直接操作电子设计项目：放置与连线原理图元件、实时布局布线 PCB、运行 ERC/DRC 等设计检查、导出 Gerber/BOM/贴片等生产文件、检索 JLCPCB 元件目录。提供 21 个按需工具集共 237 个工具，附捆绑的技能与 Agent 文件。本地运行，不向 Orchis.ai 发送遥测数据。闭源，beta 期间免费，1.0 后个人/学生/爱好者仍免费，企业需商业许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 237 个工具、21 个按需工具集，覆盖原理图、PCB 布局布线、检查与制造导出
- 通过 KiCad 官方 IPC API 与 kicad-cli 工作，输出普通可编辑的 KiCad 项目
- 捆绑 Claude/Codex 技能与 Agent，konnect init 一键安装指导文件
- 本地运行：无遥测、无分析、无更新检查

## 适用场景

- 让 Claude/Codex 直接在 KiCad 项目里放置元件、布线、跑 DRC
- 从 USB-C、LDO、STM32 等参考电路模板起步设计
- AI 辅助完成 Gerber、BOM、贴片文件等生产导出
- 搜索 JLCPCB 元件目录并获取替代料建议

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L13: **Your AI designs the board. KiCad stays in charge.** Konnect-EDA is a native KiCad
> L18: **237 tools across 21 on-demand toolsets.** Schematic capture, PCB layout and
> L26: > Konnect-EDA is closed source; to help build it,
> L31: student and individual developer use stays free, with a free license key. Only

## 星数曲线

```mermaid
xychart-beta
    title "Orchis-ai-LLC/Konnect-EDA 星数(近 26 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 168 --> 303
    line [179, 180, 182, 185, 187, 191, 194, 206, 207, 210, 212, 218, 226, 230, 237, 245, 248, 250, 256, 264, 267, 271, 277, 282, 287, 292]
```

2026-11-18 179 → 2026-12-17 292（+113）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `2e1090398f4f` · [字段定义](../../DATASET.md)*
