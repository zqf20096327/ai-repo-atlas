# harumiWeb/exstruct

⭐ 204 · Python · BSD-3-Clause · 推送 2026-12-02 · [GitHub](https://github.com/harumiWeb/exstruct) · [官网](https://harumiweb.github.io/exstruct/) · 个人维护

**为 LLM/RAG 与 AI agent 提供 Excel 结构化提取与补丁式编辑**

ExStruct 将 Excel 工作簿读取为结构化 JSON/YAML/TOON，输出单元格、形状、图表、SmartArt、表格候选、合并单元格与打印区域，并提供 JSON 补丁式编辑 CLI（patch/make/validate）与 stdio MCP 服务器供宿主托管集成。Windows COM 环境做完整提取；Linux/macOS 走 OOXML 直接解析或 LibreOffice 桥接的尽力提取。附带面向 agent 的 CLI Skill，定位为 LLM/RAG 预处理与本地自动化工具。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Excel 转结构化 JSON/YAML/TOON，覆盖形状、图表、公式映射、超链接与表格候选
- light/standard/verbose 多种输出模式，非 COM 环境自动降级为 OOXML 解析
- JSON 补丁式编辑 CLI，支持 dry-run→检查→应用的安全编辑流程
- 提供 stdio MCP 服务器与 npx 安装的 agent Skill

## 适用场景

- 为 LLM/RAG 管线把 Excel 预处理成结构化文本
- 让 AI agent 通过 MCP 安全读取和修改工作簿
- 在无 Excel 的 Linux/macOS 环境批量解析 xlsx/xlsm

## 场景标签

`RAG` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L27: ExStruct reads Excel workbooks into structured data and applies patch-based
> L30: options tuned for LLM/RAG preprocessing, reviewable edit flows, and local
> L141: ## MCP Server (stdio)

## 星数曲线

```mermaid
xychart-beta
    title "harumiWeb/exstruct 星数(近 7 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-20", "2026-11-26", "2026-11-28", "2026-12-05"]
    y-axis "stars" 201 --> 205
    line [203, 204, 203, 202, 203, 204, 204]
```

2026-11-02 203 → 2026-12-05 204（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `677f2a929039` · [字段定义](../../DATASET.md)*
