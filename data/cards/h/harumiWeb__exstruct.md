# harumiWeb/exstruct

⭐ 222 · Python · BSD-3-Clause · 推送 2026-12-09 · [GitHub](https://github.com/harumiWeb/exstruct) · [官网](https://harumiweb.github.io/exstruct/) · 个人维护

**为 LLM/RAG 管线提供 Excel→结构化 JSON 提取的 Python 库**

ExStruct 将 Excel 工作簿读取为结构化数据，输出单元格、形状、图表、SmartArt、表格候选、合并单元格、打印区域等，支持 JSON/YAML/TOON 输出与四种模式（light/libreoffice/standard/verbose）。Windows COM 环境可富提取，Linux/macOS 走 OOXML 直接解析或 LibreOffice 桥接。提供提取 API、基于补丁合同的编辑 CLI（patch/make/validate/ops）以及带路径限制与审批控制的 MCP 服务器，面向 LLM/RAG 预处理与本地自动化场景。需 Python ≥3.11.5。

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

- Excel→结构化 JSON，含单元格、形状、图表、SmartArt、表格候选与公式映射
- 四种输出模式：light 直读 OOXML，libreoffice/standard/verbose 覆盖不同环境
- 编辑 CLI 提供 dry-run 审查流程与 validate→dry-run→inspect→apply 工作流
- 提供 stdio MCP 服务器与面向 agent 的 exstruct-cli Skill

## 适用场景

- 把 Excel 表格、图表、形状转为结构化 JSON 供 RAG 检索使用
- 让 AI agent 通过 MCP 服务器在受控路径下读写工作簿
- 按补丁操作批量编辑工作簿并先做 dry-run 审查
- 非 Windows 环境下用 OOXML 解析或 LibreOffice 提取 Excel 内容

## 场景标签

`RAG` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L27: ExStruct reads Excel workbooks into structured data and applies patch-based
> L29: JSON-first editing CLI, and an MCP server for host-managed integrations, with
> L147: MCP is the integration / compatibility layer around the same editing core. Use

## 星数曲线

```mermaid
xychart-beta
    title "harumiWeb/exstruct 星数(近 8 点)"
    x-axis ["2026-11-18", "2026-11-20", "2026-11-26", "2026-11-28", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-17"]
    y-axis "stars" 200 --> 224
    line [203, 202, 203, 204, 207, 221, 222, 222]
```

2026-11-18 203 → 2026-12-17 222（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `406ff4572fb9` · [字段定义](../../DATASET.md)*
