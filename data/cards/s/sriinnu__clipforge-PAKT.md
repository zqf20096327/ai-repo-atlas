# sriinnu/clipforge-PAKT

⭐ 20 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/sriinnu/clipforge-PAKT) · 个人维护

**为开发者无损压缩发往 LLM 的 JSON/YAML/CSV/Markdown 数据**

PAKT 将 JSON、YAML、CSV、Markdown 和文本转换为管道分隔的紧凑形式，使 BPE 分词后的 token 数少于原文，从而降低发往 LLM 的 token 成本。压缩分四层：L1–L3 无损（decompress 逐字节还原），L4 语义层默认关闭且有损。以 npm 库、CLI、MCP 服务器、桌面应用和浏览器扩展形式提供，另含 Claude Code 集成（doctor 分析、压缩状态、Bash spill）。README 明确说明对小型深嵌套配置可能反而膨胀（实测 +25%），桌面应用仅在 macOS 验证，浏览器扩展未提交商店。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- L1–L3 无损压缩，decompress() 逐字节还原输入
- 确定性运行，不调用模型：无推理成本、无额外延迟
- 提供 MCP 服务器（8 个工具）与 Claude Code hook 集成
- pakt_inspect/pakt auto 在压缩前判断数据是否值得压缩

## 适用场景

- 发送重复或表格型 JSON/日志/CSV 给 LLM 时降低 token 成本
- 通过 MCP 服务器让 agent 循环中的工具结果自动压缩
- 用 pakt doctor 分析 Claude Code 的 token 开销分布
- 利用 prompt-cache 前缀稳定性配合服务商缓存降本

## 场景标签

 · 领域:LLM 基础设施/数据压缩

## 证据(README 行号)

> L13: **PAKT** (Pipe-Aligned Kompact Text) converts JSON, YAML, CSV, Markdown, and text into a compact pipe-delimited for
> L87: - **MCP server** — `pakt serve --stdio` exposes `pakt_compress`, `pakt_auto`, `pakt_inspect`, `pakt_stats`, `pakt_e
> L92: ## Claude Code: compaction, Bash spill, doctor

## 星数曲线

```mermaid
xychart-beta
    title "sriinnu/clipforge-PAKT 星数(近 2 点)"
    x-axis ["2026-11-25", "2026-12-24"]
    y-axis "stars" 19 --> 21
    line [20, 20]
```

2026-11-25 20 → 2026-12-24 20（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `991eb221e3ef` · [字段定义](../../DATASET.md)*
