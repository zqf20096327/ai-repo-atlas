# kucherenko/jscpd

⭐ 6,772 · Rust · MIT · 推送 2027-01-01 · [GitHub](https://github.com/kucherenko/jscpd) · [官网](https://jscpd.dev) · 个人维护

**给开发者的跨 225 种语言代码重复检测工具，含 AI 接口**

Rust 实现的代码重复检测 CLI：按各语言自身词法规则分词后用滚动 Rabin-Karp 哈希查找重复 token 序列，支持 Type-2/3 克隆及实验性 Type-4 语义克隆（依赖代码嵌入模型，可走 OpenAI 兼容 API）。附带死代码检测、复杂度排名、git 历史趋势与 0-100 健康分。内置 MCP server 与 LSP 供 AI 助手和编辑器调用，提供 15 种报告器（含省 token 的 ai reporter）、GitHub Action 与 SARIF 输出。以自包含二进制分发，8 平台预编译。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 225 种语言格式的语言感知分词与 Rabin-Karp 重复检测
- 内置 MCP server（--mcp）供 AI 助手查询代码库克隆
- 死代码检测、复杂度排名、git 历史趋势与健康评分
- SARIF/HTML/badge 等 15 种报告器与 GitHub Action

## 适用场景

- 扫描项目找出复制粘贴的重复代码并在 CI 中设阈值拦截
- 让 AI 编码助手通过 MCP 检查片段是否与代码库重复
- 检测 JavaScript/TypeScript/Python 中无人调用的死代码
- 跟踪仓库重复率与健康分随提交的演变趋势

## 场景标签

 · 领域:开发者工具/代码质量

## 证据(README 行号)

> L16: > Duplicate code detector for 220+ languages — plus dead code, complexity hotspots, duplication and health trends o
> L111: - **`--mcp`** — built-in MCP server over stdio with fully described tools: point your AI assistant at the binary a

## 星数曲线

```mermaid
xychart-beta
    title "kucherenko/jscpd 星数(近 24 点)"
    x-axis ["2026-12-04", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 6646 --> 6780
    line [6657, 6662, 6666, 6676, 6683, 6689, 6693, 6697, 6703, 6706, 6712, 6716, 6720, 6728, 6731, 6738, 6744, 6747, 6756, 6755, 6762, 6764, 6769, 6769]
```

2026-12-04 6,657 → 2027-01-02 6,769（+112）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `582717f85343` · [字段定义](../../DATASET.md)*
