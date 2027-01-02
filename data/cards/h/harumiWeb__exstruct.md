# harumiWeb/exstruct

⭐ 225 · Python · BSD-3-Clause · 推送 2026-12-27 · [GitHub](https://github.com/harumiWeb/exstruct) · [官网](https://harumiweb.github.io/exstruct/) · 个人维护

**将 Excel 转为结构化 JSON 供 LLM/RAG 与 AI agent 使用的提取引擎**

ExStruct 以 Python 库、CLI 和 MCP server 三种形态提供：把 Excel 工作簿读取为包含单元格、形状、图表、SmartArt、表格候选、合并区域、打印分页的结构化 JSON/YAML/TOON。Windows/COM 环境可做完整提取，Linux/macOS 通过直接 OOXML 解析或 LibreOffice 运行时做 best-effort 提取。编辑侧提供 patch/make/validate 的补丁式 CLI 工作流（dry-run 检查后应用），并通过 MCP server 向 agent 暴露 9 个工具，附带 SKILL.md 格式的 agent 技能。要求 Python 3.11.5+。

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

- Excel→JSON 提取，含形状/图表/SmartArt/表格候选/公式映射，四种输出模式
- light 模式直接 OOXML 解析，无需 Excel COM 或 LibreOffice
- 补丁式编辑 CLI：validate→dry-run→apply 的可审查工作流
- MCP server 提供 9 个 agent 工具，支持 uvx 免安装运行

## 适用场景

- 把表格数据预处理成 LLM/RAG 管线可用的结构化 JSON
- 让 AI agent 通过 MCP 安全地读写 Excel 工作簿
- 在无 Excel 的 Linux/macOS 服务器上批量解析 xlsx/xlsm

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L29: JSON-first editing CLI, and an MCP server for host-managed integrations, with
> L30: options tuned for LLM/RAG preprocessing, reviewable edit flows, and local

## 星数曲线

```mermaid
xychart-beta
    title "harumiWeb/exstruct 星数(近 8 点)"
    x-axis ["2026-12-04", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-21", "2026-12-25", "2027-01-01", "2027-01-02"]
    y-axis "stars" 202 --> 227
    line [204, 207, 221, 222, 223, 224, 225, 225]
```

2026-12-04 204 → 2027-01-02 225（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `5b6999fc83a2` · [字段定义](../../DATASET.md)*
