# aipoch/open-science

⭐ 5,595 · TypeScript · Apache-2.0 · 推送 2026-11-29 · [GitHub](https://github.com/aipoch/open-science) · [官网](https://aipoch.com/open-science) · 组织维护

**面向科研人员的本地优先 AI 研究工作台，产出可复现的研究记录**

本地优先、模型无关的桌面研究工作台：用户描述研究目标后由 agent 执行任务，支持 Python/R Notebook 执行、文件版本追溯（Provenance）、Zotero 文献导入与筛选。结果可导出为 .science 研究包供他人检验证据链，或生成带英文旁白的 Research Film（HTML/MP4）。通过 MCP 暴露 Core/Research/Literature 三组服务器供外部 agent 客户端接入。提供 macOS/Windows/Linux 桌面安装包及独立 CLI，Apache 2.0 许可，附 arXiv 预印本与基准结果。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- .science 研究包导出与 Provenance 文件版本溯源，可复现执行历史
- MCP 三组服务器（Core/Research/Literature）供外部 agent 客户端接入
- Python/R Notebook 执行与本地 PDF/OCR 能力
- 桌面安装包 + 独立 CLI（自带 Node.js）+ npm 包多种分发方式

## 适用场景

- 导入 Zotero 文献并按标准筛选论文、核对原文 PDF
- 在 Notebook 中运行 Python/R 分析数据并查看结果图表
- 导出 .science 包与同行共享结果背后的证据链
- 让自有 agent 通过 MCP 连接并操作工作台

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L3:  AIPOCH Open-Science is a local-first open-source AI research workbench for reproducible science, with flexible mode
> L214: |Review literature|Import references from Zotero, screen papers against your criteria, and open the source PDFs to

## 星数曲线

```mermaid
xychart-beta
    title "aipoch/open-science 星数(近 27 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-01"]
    y-axis "stars" 5331 --> 5619
    line [5390, 5396, 5401, 5409, 5414, 5355, 5494, 5510, 5515, 5522, 5525, 5528, 5531, 5538, 5543, 5545, 5551, 5555, 5557, 5561, 5571, 5575, 5581, 5585, 5591, 5595, 5595]
```

2026-10-29 5,390 → 2026-12-01 5,595（+205）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `9f47e1283ef5` · [字段定义](../../DATASET.md)*
