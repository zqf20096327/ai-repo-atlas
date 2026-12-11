# kucherenko/jscpd

⭐ 6,676 · Rust · MIT · 推送 2026-12-10 · [GitHub](https://github.com/kucherenko/jscpd) · [官网](https://jscpd.dev) · 个人维护

**面向开发者的 224 种语言代码重复检测与代码健康评分 CLI**

基于 Rust 引擎、以自包含二进制分发的代码重复检测工具：按各语言自身的词法规则做 tokenization，用 Rabin-Karp 滚动哈希识别重复 token 序列，支持 Type-2（改名）、Type-3（近似）、Type-4（语义，实验性，用代码嵌入模型）克隆。附带死代码检测、复杂度排名、git 历史趋势、0-100 健康评分、15 种报告器（含 SARIF/HTML/AI）、GitHub Action、LSP 与 MCP 服务器（供 AI agent 调用扫描与对比）。支持 npm/PyPI/Cargo/Homebrew/Nix/Docker 多渠道安装。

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

- 224 种语言格式的语言感知 tokenization 与跨格式克隆检测
- 实验性 Type-4 语义克隆：用代码嵌入模型或任意 OpenAI 兼容 API
- 内置 MCP 服务器与 token 节省的 AI 报告器
- 死代码检测、复杂度排名、git 历史趋势与综合健康评分

## 适用场景

- 在 CI 中用阈值与基线门禁拦截新增重复代码
- 扫描 monorepo 中跨包/跨团队的重复代码
- 让 AI agent 通过 MCP 检查代码片段与代码库的克隆
- 为重构定位死代码与复杂度热点文件

## 场景标签

 · 领域:开发者工具/代码质量

## 证据(README 行号)

> L16: > Duplicate code detector for 220+ languages — plus dead code, complexity hotspots, duplication and health trends o
> L110: - **`--mcp`** — built-in MCP server over stdio with fully described tools: point your AI assistant at the binary a

## 星数曲线

```mermaid
xychart-beta
    title "kucherenko/jscpd 星数(近 23 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 6527 --> 6689
    line [6540, 6549, 6551, 6558, 6569, 6572, 6575, 6585, 6589, 6592, 6605, 6620, 6626, 6632, 6635, 6637, 6641, 6649, 6657, 6662, 6666, 6676, 6676]
```

2026-11-12 6,540 → 2026-12-11 6,676（+136）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `f8667b2f8f84` · [字段定义](../../DATASET.md)*
