# NameetP/pdfmux

⭐ 88 · Python · MIT · 推送 2026-11-24 · [GitHub](https://github.com/NameetP/pdfmux) · [官网](https://pdfmux.com) · 个人维护

**PDF 提取与自审计工具：为 RAG 管线提供带页级校验的文档解析**

pdfmux 是一个 Python/CLI 形式的 PDF 提取工具：按页面内容类型在 7 个内置后端间路由，低置信度页面可用 BYOK LLM 兜底重提，并对无法读取的页面给出标记而非静默丢弃。v1.8.1 起提供 verify 命令，可对任意提取引擎的输出对照源 PDF 打分，输出 PASS/REVIEW/FAIL、置信度、覆盖率与被静默丢弃的页码；清单带 SHA-256 签名。Cloud 侧提供 Ed25519 签名清单，验证离线免费，生成付费。支持 RAG 分块、schema 提取、批处理、MCP server。要求 Python 3.11+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按页路由 7 个内置提取后端，失败页自动换更强后端重提
- pdfmux verify 可审计任意引擎输出，检出静默丢弃页
- 提取清单带 SHA-256 内容签名；Cloud 版出 Ed25519 签名清单，离线验证
- MCP server（7 个工具）供 AI agent 经 stdio/HTTP 读取 PDF

## 适用场景

- 为 RAG 索引准备 PDF 文本并核对是否有页面丢失
- 用 verify 检查现有提取管线的静默失败页
- 发票/合同/简历等固定类型文档的结构化提取
- 让 agent 通过 MCP 工具读取并校验 PDF

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L15: - **Self-healing extraction.** The only PDF extractor that audits its own output. Catches blank pages, scrambled co
> L76: `pdfmux verify` audits **any extraction engine's output** against the source PDF and tells you which pages it silen

## 星数曲线

```mermaid
xychart-beta
    title "NameetP/pdfmux 星数(近 7 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-11-06", "2026-11-08", "2026-11-14", "2026-11-26", "2026-12-01"]
    y-axis "stars" 83 --> 89
    line [85, 86, 84, 86, 87, 88, 88]
```

2026-10-29 85 → 2026-12-01 88（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 mid · 依据 README sha `3e79e79aaece` · [字段定义](../../DATASET.md)*
