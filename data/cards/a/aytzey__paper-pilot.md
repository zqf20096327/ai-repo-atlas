# aytzey/paper-pilot

⭐ 17 · Python · MIT · 推送 2026-11-15 · [GitHub](https://github.com/aytzey/paper-pilot) · [官网](https://github.com/aytzey/paper-pilot) · 个人维护

**本地 MCP 服务器：为 AI 客户端提供论文检索、下载与全文阅读工具**

以 MCP 服务器形式连接 Codex、Claude Code 等已有 AI 客户端，提供六大学术数据库检索（Semantic Scholar、OpenAlex、arXiv、Crossref、Europe PMC、DOAJ）、经 arXiv/PubMed Central/Unpaywall 获取全文 PDF、分批返回页面文本与图像、保留 DOI 与页码证据链，并支持可选 Zotero 同步。服务器本身不含 LLM，推理由客户端 agent 完成；各响应按客户端截断上限（Codex 约 10k tokens、Claude Code 25k）分批，避免内容被静默截断。安装需 Python 3.11+ 与 uv，无账户或必填 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 接入六个学术数据库与 Unpaywall 全文获取路径
- 分批返回全文文本与页面图像，响应按客户端截断上限定长
- 保留来源、DOI、PDF 页码与提取警告的证据链
- 提供 CLI demo，可在无 AI 客户端时试用工具

## 适用场景

- 让已有的 Claude Code/Codex agent 检索并通读论文后给出带页码引用的分析
- 围绕一个工程决策跨学科调研文献并对比方法与条件
- 核对某篇 PDF 的图表与结论前提
- 将可开放获取的论文整理进 Zotero 库

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L5: Search six academic databases, read methods and results page by page, inspect figures, and get back to the decision 
> L80: Search covers **Semantic Scholar, OpenAlex, arXiv, Crossref, Europe PMC, and DOAJ**. To get the full text, `downloa
> L140: These are different starting points, not a quality ranking. Paper Pilot does not include its own LLM or require a 

## 星数曲线

```mermaid
xychart-beta
    title "aytzey/paper-pilot 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-10", "2027-01-01"]
    y-axis "stars" 15 --> 18
    line [16, 17, 17]
```

2026-12-02 16 → 2027-01-01 17（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `2029bfa0ea39` · [字段定义](../../DATASET.md)*
