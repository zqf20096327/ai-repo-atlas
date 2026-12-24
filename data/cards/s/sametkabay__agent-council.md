# sametkabay/agent-council

⭐ 5 · TypeScript · MIT · 推送 2026-12-08 · [GitHub](https://github.com/sametkabay/agent-council) · [官网](https://sametkabay.github.io/agent-council/) · 个人维护

**浏览器内 LLM 多智能体议会：并行回答、匿名互评、修订排序**

纯前端运行的 council 应用：2–6 个席位（默认 3）同时回答同一问题，各智能体匿名互评并修订 2–4 轮，评分用中位数与 Borda 计数在代码中合并得出排名。无后端，API key 保存在浏览器 sessionStorage，可直接部署到 GitHub Pages 等静态托管。支持多提供商与任意 OpenAI 兼容端点，含会话历史（IndexedDB）、调用检查器与无需密钥的录制回放，可安装为 PWA。本地运行需 Node 24。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多席位并行回答与匿名互评修订（2–6 席位、2–4 轮）
- 排名由代码计算：中位数 + Borda 计数，非模型裁判
- 无后端，密钥仅存浏览器，支持 GitHub Pages 静态部署
- 调用检查器与免密钥的示例录制回放

## 适用场景

- 对比多个模型对同一问题的回答质量
- 无需自建服务器的多智能体实验沙盒
- 使用 Ollama 本地模型离线进行议会会话
- 教学中展示 LLM 互评与共识机制

## 场景标签

`多智能体` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L5:  An open-source, browser-native council. Several agents answer the same question in parallel, score each other anony
> L43: - **Providers.** OpenAI, Anthropic, Gemini, and any OpenAI-compatible endpoint: OpenRouter, Groq, Mistral, DeepSeek

## 星数曲线

```mermaid
xychart-beta
    title "sametkabay/agent-council 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-19", "2026-12-24"]
    y-axis "stars" 3 --> 6
    line [4, 5, 5]
```

2026-12-03 4 → 2026-12-24 5（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `73aeaa713938` · [字段定义](../../DATASET.md)*
