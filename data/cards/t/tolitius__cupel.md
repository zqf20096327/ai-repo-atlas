# tolitius/cupel

⭐ 65 · Python · Apache-2.0 · 推送 2026-11-22 · [GitHub](https://github.com/tolitius/cupel) · [官网](https://cupel.run) · 个人维护

**用自定义 prompt 和可配置 judge 给本地/云端 LLM 打分的评测工具**

以 Python 包与安装脚本分发的 LLM 评测工具：用自定义 prompt 集（含多轮对话与工具调用）让被测模型生成回答，由任选的 judge 模型按 0–3 量规打分并给出理由，结果以 JSON 保存并在浏览器仪表盘中呈现排行榜、分数-速度散点与分类雷达图。自动探测常见本地推理服务器端口，支持从预设添加云端 provider 并验证 API key，LLM 可辅助生成 prompt 与量规；还支持将当前榜单发布为只读公开页（发布前扫描剔除敏感内容）。UI 打包在包内，启动后运行于 localhost:8042。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地+云端多 provider 接入，自动探测本地推理服务器已知端口
- 可配置 judge 模型按 0–3 量规打分并输出推理
- 多轮对话与工具调用支持，`<think>` 块自动分离
- LLM 辅助撰写 prompt 与量规；结果保存为 JSON 并可发布公开榜单

## 适用场景

- 对本地部署的模型跑自定义 prompt 集并按分数比较
- 在浏览器中浏览各模型按类别的准确率与速度
- 把自己的评测榜单发布为只读公开页面

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L5: score local and cloud LLMs with custom prompts and a configurable judge
> L37: - **local + cloud** — oMLX, Ollama, LM Studio, SGLang, OpenRouter, Anthropic, OpenAI
> L38: - **configurable judge** — any model can score responses on a 0–3 rubric with reasoning

## 星数曲线

```mermaid
xychart-beta
    title "tolitius/cupel 星数(近 3 点)"
    x-axis ["2026-11-01", "2026-11-08", "2026-12-04"]
    y-axis "stars" 63 --> 66
    line [64, 65, 65]
```

2026-11-01 64 → 2026-12-04 65（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `070026c40e92` · [字段定义](../../DATASET.md)*
