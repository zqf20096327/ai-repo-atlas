# Orchis-ai-LLC/Konnect-EDA

⭐ 322 · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/Orchis-ai-LLC/Konnect-EDA) · [官网](https://konnect-eda.orchis.ai) · 组织维护

**给 KiCad 11 用户的 AI 辅助 PCB 设计 MCP 插件**

一个原生 KiCad 11 插件（单个 Rust 二进制），通过 MCP 协议让 Claude、Codex 等 AI 助手直接编辑原理图与 PCB，输出仍是普通 KiCad 工程文件。提供 23 个引导式工具，覆盖零件接地、原理图绘制与校验、板层设置、布线到生产文件导出六个阶段，每阶段以基于存档文件的检查收尾。经 KiCad IPC API 与 kicad-cli 操作，本地运行、无遥测。闭源商业软件，beta 期免费，1.0 后个人使用仍免费，企业需商业许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 23 个引导式工具，分六阶段并带阶段检查
- 通过 MCP（stdio 或 HTTP）接入 Claude/Codex 等 AI 客户端
- 经 KiCad 官方 IPC API 与 kicad-cli 直接操作工程
- 本地运行，不发送遥测数据；附独立原理图查看器

## 适用场景

- 让 AI 助手根据数据手册绘制原理图并完成检查
- AI 布局与差分对布线后导出 Gerber/BOM 生产文件
- 独立查看器实时渲染 AI 或 KiCad 保存的原理图

## 场景标签

 · 领域:EDA/电子设计自动化

## 证据(README 行号)

> L13: **Your AI designs the board. KiCad stays in charge.** Konnect-EDA is a native KiCad
> L15: design schematics and PCBs through the Model Context Protocol
> L73: |Connection to your AI|MCP over stdio (default), or HTTP (`transport = "http"` or `"both"`)|

## 星数曲线

```mermaid
xychart-beta
    title "Orchis-ai-LLC/Konnect-EDA 星数(近 26 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 196 --> 333
    line [207, 210, 212, 218, 226, 230, 237, 245, 248, 250, 256, 264, 267, 271, 277, 282, 287, 292, 297, 302, 306, 309, 315, 317, 319, 322]
```

2026-11-27 207 → 2026-12-26 322（+115）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `9a4612167fc1` · [字段定义](../../DATASET.md)*
