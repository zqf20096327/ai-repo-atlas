# kucherenko/jscpd

⭐ 6,764 · Rust · MIT · 推送 2026-12-30 · [GitHub](https://github.com/kucherenko/jscpd) · [官网](https://jscpd.dev) · 个人维护

**面向开发者的代码重复检测工具，覆盖 220+ 语言**

Rust 引擎的代码重复检测 CLI：按各语言自身的注释/字符串规则做分词，用滚动 Rabin-Karp 哈希跨文件查找重复 token 序列；可选 pass 检测仅改名/改值的 Type-2、少量编辑行的 Type-3 重复，实验性功能用代码嵌入模型检测语义等价的 Type-4 重复。此外提供死代码检测、复杂度排序、git 历史趋势和综合健康分。以自包含二进制分发，无需运行时；内置 MCP server 与省 token 的 AI reporter 供 agent 调用。语义检测与跨库对比需另行下载嵌入模型或接入 OpenAI 兼容 API。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 语言感知分词 + Rabin-Karp 哈希检测 225 种格式的重复代码
- MCP server（--mcp）让 AI 助手查询代码库克隆情况
- 15 种 reporter（含 SARIF/HTML/badge/ai），GitHub Action 上传 Code Scanning
- --dead-code/--complexity/--history/--health 等代码健康扩展功能

## 适用场景

- 在 CI 中按阈值门禁新引入的重复代码
- 为 AI coding agent 提供 MCP 工具检测代码片段与代码库的克隆
- 清理项目中的死代码与复杂度热点文件
- 为编辑器（Neovim/JetBrains 等）提供 LSP 实时重复诊断

## 场景标签

 · 领域:开发者工具/代码质量

## 证据(README 行号)

> L16: > Duplicate code detector for 220+ languages — plus dead code, complexity hotspots, duplication and health trends o
> L111: - **`--mcp`** — built-in MCP server over stdio with fully described tools: point your AI assistant at the binary a
> L77: jscpd v5 is a Rust engine that ships as a self-contained binary — no runtime required — under two npm names (`jscpd

## 星数曲线

```mermaid
xychart-beta
    title "kucherenko/jscpd 星数(近 24 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 6629 --> 6776
    line [6641, 6649, 6657, 6662, 6666, 6676, 6683, 6689, 6693, 6697, 6703, 6706, 6712, 6716, 6720, 6728, 6731, 6738, 6744, 6747, 6756, 6755, 6762, 6764]
```

2026-12-02 6,641 → 2026-12-31 6,764（+123）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `6eedace56d48` · [字段定义](../../DATASET.md)*
