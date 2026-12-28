# kucherenko/jscpd

⭐ 6,755 · Rust · MIT · 推送 2026-12-27 · [GitHub](https://github.com/kucherenko/jscpd) · [官网](https://jscpd.dev) · 个人维护

**面向开发者的源代码复制粘贴/重复代码检测器**

Rust 引擎的重复代码检测工具，支持 224 种语言格式的语言感知分词与 Rabin-Karp 滚动哈希检测；可选开启 Type-2（改名）、Type-3（近似）、Type-4（语义，实验性，需嵌入模型）检测，另提供死代码、复杂度、git 历史趋势与综合健康分。以自包含二进制分发，无需运行时，输出 15 种报告格式（含 SARIF/HTML/badge/ai），内置 MCP 服务器供 AI 助手调用，LSP 模式可接入多种编辑器。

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

- 224 种语言格式的语言感知 token 级检测，跨格式匹配
- Type-2/3/4 克隆检测：改名、近似、语义嵌入（实验性）
- 内置 MCP 服务器与 token 高效的 ai reporter 供 LLM 管线使用
- 15 种报告格式、git 历史趋势与 0-100 健康评分

## 适用场景

- CI 中以阈值/基线拦截新增重复代码
- 通过 MCP 让 AI 助手查询代码库克隆情况
- 排查项目中的死代码与复杂度热点
- 跨 JavaScript/TypeScript 等格式检测克隆

## 场景标签

 · 领域:开发者工具/代码质量

## 证据(README 行号)

> L16: > Duplicate code detector for 220+ languages — plus dead code, complexity hotspots, duplication and health trends o
> L110: - **`--mcp`** — built-in MCP server over stdio with fully described tools: point your AI assistant at the binary a

## 星数曲线

```mermaid
xychart-beta
    title "kucherenko/jscpd 星数(近 24 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 6623 --> 6768
    line [6635, 6637, 6641, 6649, 6657, 6662, 6666, 6676, 6683, 6689, 6693, 6697, 6703, 6706, 6712, 6716, 6720, 6728, 6731, 6738, 6744, 6747, 6756, 6755]
```

2026-11-29 6,635 → 2026-12-28 6,755（+120）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `72073f85a488` · [字段定义](../../DATASET.md)*
