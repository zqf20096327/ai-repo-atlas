# vasu-devs/JustHireMe

⭐ 2,297 · Python · AGPL-3.0 · 推送 2026-12-26 · [GitHub](https://github.com/vasu-devs/JustHireMe) · [官网](https://www.JustHireMe.ai) · 个人维护

**本地优先的 AI 求职工作台：抓取职位、匹配排序、生成求职材料**

面向求职者的桌面应用（Tauri + Python sidecar），覆盖职位抓取、质量过滤、可解释排序、画像匹配（Kuzu 图 + LanceDB 向量）、以及简历/求职信/外联文案的定制生成。默认无 API key 运行：本地 ONNX 嵌入模型与 Ollama 或 Claude Code CLI 驱动 LLM 步骤；OpenAI 等 15+ 付费供应商可选。数据本地存储，浏览器自动投递默认关闭、需逐人授权，CAPTCHA 等场景转人工。提供 Windows/macOS/Linux 安装包与自动更新，macOS 包未公证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 抓取 ATS 职位板、RSS、Hacker News、Reddit 等多来源并用确定性质量门过滤
- 可解释匹配：确定性评分 + 本地 Kuzu 图 GraphRAG 证据 + LanceDB 语义搜索
- 本地 ONNX 嵌入（all-MiniLM-L6-v2）与哈希回退，语义匹配全程离线、无需 API key
- 生成定制简历 PDF、求职信 PDF、LinkedIn 留言与冷邮件草稿

## 适用场景

- 把多来源职位聚合到本地并过滤过期/垃圾岗位
- 基于自己的简历画像做可解释的岗位匹配排序
- 为特定岗位一键生成定制简历与求职信草稿
- 在无 API key 的本地环境下运行 LLM 步骤

## 场景标签

`AI 写作` `网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L35: JustHireMe is an AGPL-licensed, local-first desktop workbench for people who are tired of noisy job boards and blac
> L60: |Local embeddings|Bundled ONNX model (`all-MiniLM-L6-v2`) with a deterministic hashing fallback — semantic matching
> L61: |Keyless by default|Discovery, ranking, and generation all run with zero API key — local Ollama or your existing Cl

## 星数曲线

```mermaid
xychart-beta
    title "vasu-devs/JustHireMe 星数(近 14 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-12-02", "2026-12-06", "2026-12-09", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-27"]
    y-axis "stars" 2278 --> 2298
    line [2279, 2282, 2285, 2284, 2288, 2290, 2291, 2292, 2293, 2294, 2295, 2294, 2296, 2297]
```

2026-11-28 2,279 → 2026-12-27 2,297（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `15a4ee2d5b6f` · [字段定义](../../DATASET.md)*
