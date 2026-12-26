# kucherenko/jscpd

⭐ 6,747 · Rust · MIT · 推送 2026-12-25 · [GitHub](https://github.com/kucherenko/jscpd) · [官网](https://jscpd.dev) · 个人维护

**面向开发者的代码重复检测 CLI：扫描 220+ 种语言并给出健康评分**

jscpd 是源代码复制粘贴检测工具：按各语言自身的词法规则做分词，用 Rabin-Karp 滚动哈希查找跨文件重复 token 序列，支持 Type-2（仅改名）、Type-3（近似）克隆及实验性的语义克隆（基于代码嵌入模型或 OpenAI 兼容 API）。另提供死代码检测、复杂度排名、git 历史趋势与 0-100 健康评分。Rust 引擎、自包含二进制，内置 MCP server、LSP 与省 token 的 AI reporter。提供 GitHub Action，默认上传 SARIF 到 Code Scanning。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 224 种语言格式的语言感知分词与跨格式检测
- Type-2/3 克隆检测与实验性 Type-4 语义克隆（--semantic）
- 内置 MCP server（--mcp）与 LSP（--lsp），供 AI 助手与编辑器接入
- 15 种报告器含 SARIF/HTML/badge，GitHub Action 上传 SARIF

## 适用场景

- CI 中用基线机制只对新引入的重复代码拦截
- 检测 monorepo 中跨模块或跨团队边界的代码复制
- 扫描死代码与复杂度热点并生成健康评分
- 让 AI agent 通过 MCP 查询代码库中的克隆情况

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L16: > Duplicate code detector for 220+ languages — plus dead code, complexity hotspots, duplication and health trends o
> L110: - **`--mcp`** — built-in MCP server over stdio with fully described tools: point your AI assistant at the binary a
> L66: |AI-Ready|AI reporter, agent skills, MCP server|

## 星数曲线

```mermaid
xychart-beta
    title "kucherenko/jscpd 星数(近 24 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 6614 --> 6759
    line [6626, 6632, 6635, 6637, 6641, 6649, 6657, 6662, 6666, 6676, 6683, 6689, 6693, 6697, 6703, 6706, 6712, 6716, 6720, 6728, 6731, 6738, 6744, 6747]
```

2026-11-27 6,626 → 2026-12-26 6,747（+121）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `85697f1e0f1b` · [字段定义](../../DATASET.md)*
