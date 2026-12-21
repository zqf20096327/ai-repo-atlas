# Mattbusel/LLM-Hallucination-Detection-Script

⭐ 19 · Rust · MIT · 推送 2026-12-16 · [GitHub](https://github.com/Mattbusel/LLM-Hallucination-Detection-Script) · [官网](https://mattbusel.github.io/LLM-Hallucination-Detection-Script/) · 个人维护 · 中文 README

**从 token logprobs 高亮可疑幻觉词的 Rust CLI，无需二次模型调用**

读取 LLM 输出中已存在的 token logprobs，标注低置信度词汇并显示次候选 token，生成 HTML 热力图报告，支持 terminal/HTML/Markdown/JSON 输出。以 Rust CLI 形式发布于 crates.io（llm-token-visualizer），提供 Windows .exe 下载，附 `--fail-on-flag` 选项使低置信度输出触发 CI 失败。README 给出 4,000-token 答案 9.0 ms 的检测耗时数据，并提及 Llama 3.1 答案中的标注示例。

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

- 读取 token logprobs 高亮低置信词，无需二次 LLM 调用
- 显示被标记词旁的次候选 token
- --fail-on-flag 将低置信输出转为 CI 失败
- 输出 terminal/HTML/Markdown/JSON 多格式报告

## 适用场景

- 在 CI 中对 LLM 输出做低置信度门禁
- 阅读 LLM 回答前先查看需要核实的词
- 低置信片段自动路由到检索或人工复核

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L7: **Hallucinations leave fingerprints. *The model writes them down.*** The usual way to catch a hallucination is to pa
> L24: - **Hallucinations can fail a build.** `--fail-on-flag` turns low confidence into a CI failure.

## 星数曲线

```mermaid
xychart-beta
    title "Mattbusel/LLM-Hallucination-Detection-Script 星数(近 2 点)"
    x-axis ["2026-11-21", "2026-12-21"]
    y-axis "stars" 18 --> 20
    line [19, 19]
```

2026-11-21 19 → 2026-12-21 19（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `22fe5632957a` · [字段定义](../../DATASET.md)*
