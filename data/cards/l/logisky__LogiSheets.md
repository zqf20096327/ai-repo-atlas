# logisky/LogiSheets

⭐ 269 · Rust · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/logisky/LogiSheets) · [官网](https://www.logisheets.com/) · 组织维护 · 中文 README

**人与 AI 共用的网页电子表格，兼容 Excel 文件**

基于 Rust 引擎编译为 WebAssembly 的网页电子表格，读写真实 .xlsx 文件，同一引擎运行于浏览器与 Node.js。核心机制是 Blocks：为单元格区域提供稳定标识与 schema，Agent 以（block, field, key）语义寻址而非坐标，文件内含声明、校验规则与写策略。配套 logisheets-logician（LLM 工具定义）、内置助手 Watson 与 logisheets-mcp。桌面端为 Tauri 壳的实验版本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Blocks 机制为数据区域提供 schema、稳定 ID 与写入策略
- Rust 引擎编译 WASM，浏览器与 Node 共用同一逻辑
- logisheets-mcp 通过 Model Context Protocol 暴露引擎
- Crafts 插件系统以 JS/TS 扩展功能并注册 Agent 工具

## 适用场景

- 让 AI Agent 以语义寻址方式读写 Excel 工作簿
- 在浏览器或 Node 中读取、计算并生成带公式的 .xlsx 文件
- 在表格中嵌入可交互的小型应用（Crafts 插件）
- 人工编辑与 Agent 写入互不越界的协作场景

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L11: **The spreadsheet as common ground for people and AI.** LogiSheets is a web-based spreadsheet built on a Rust engin
> L89: |**logisheets-logician**|`packages/logician`|AI agent toolkit for operating workbooks — LLM tool definitions used b
> L91: |**logisheets-desktop**|`packages/desktop`|Desktop app — a Tauri shell that runs the web app (WASM engine) in a nat

## 星数曲线

```mermaid
xychart-beta
    title "logisky/LogiSheets 星数(近 7 点)"
    x-axis ["2026-12-04", "2026-12-07", "2026-12-16", "2026-12-20", "2026-12-26", "2026-12-30", "2027-01-02"]
    y-axis "stars" 266 --> 276
    line [275, 274, 270, 267, 268, 269, 269]
```

2026-12-04 275 → 2027-01-02 269（-6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `75c3300e53a7` · [字段定义](../../DATASET.md)*
