# vasu-devs/JustHireMe

⭐ 2,291 · Python · AGPL-3.0 · 推送 2026-12-12 · [GitHub](https://github.com/vasu-devs/JustHireMe) · [官网](https://www.JustHireMe.ai) · 个人维护

**本地优先的求职工作台：抓取职位、匹配打分并生成定制应聘材料**

基于 Tauri 桌面壳 + Python sidecar API 的本地优先应用，面向求职者。流程覆盖四阶段：从 ATS 板、RSS、Reddit 等多源抓取职位，经确定性质量门槛过滤无效岗位，用确定性规则 + 本地向量（LanceDB）+ 图谱（Kuzu）做可解释的匹配打分，最后生成定制简历 PDF、求职信与外联草稿。默认零 API key 即可运行全部 LLM 步骤（本地 Ollama 或 Claude Code/Codex CLI）；嵌入用内置 ONNX 模型 all-MiniLM-L6-v2，完全离线可用。浏览器自动投递为实验性功能，默认关闭；macOS 安装包尚未公证。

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

- 抓取—质量过滤—打分—材料生成四阶段流水线
- 本地嵌入 ONNX 模型 all-MiniLM-L6-v2，零 API key 可运行全部流程
- 基于 Kuzu 图谱的 GraphRAG 证据解释匹配得分
- 提供 Windows/macOS/Linux 安装包与内置自动更新

## 适用场景

- 从多个来源聚合职位并过滤低质量岗位
- 根据个人档案对职位做可解释的匹配打分
- 为特定岗位批量生成定制简历与求职信
- 本地管理求职线索与外联记录（CRM）

## 场景标签

`网页抓取` `AI 写作` · 领域:效率与自动化

## 证据(README 行号)

> L35: JustHireMe is an AGPL-licensed, local-first desktop workbench for people who are tired of noisy job boards and blac
> L60: |Local embeddings|Bundled ONNX model (`all-MiniLM-L6-v2`) with a deterministic hashing fallback — semantic matching
> L165: |LLM providers|Keyless: Ollama, Claude Code CLI, Codex CLI. Keyed (optional): OpenAI, Anthropic, Gemini, Groq, Dee

## 星数曲线

```mermaid
xychart-beta
    title "vasu-devs/JustHireMe 星数(近 11 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-29", "2026-12-02", "2026-12-06", "2026-12-09", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 2276 --> 2292
    line [2277, 2278, 2277, 2279, 2282, 2285, 2284, 2288, 2290, 2291, 2291]
```

2026-11-18 2,277 → 2026-12-17 2,291（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `5b8914d075b8` · [字段定义](../../DATASET.md)*
