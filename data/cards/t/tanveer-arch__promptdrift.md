# tanveer-arch/promptdrift

⭐ 18 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/tanveer-arch/promptdrift) · 个人维护

**为 LLM 提示词做 CI 回归测试与漂移监测的 CLI**

Git 原生的 CLI 与 GitHub Action，定时对未变更的提示词重复探测，区分真实契约回归与无害措辞变化，输出 observed_model_drift、stochastic_behavior、provider_error 等确定性诊断。提供 check（PR 时运行）与 monitor（定时运行）两种工作流，断言采用 exact_match/regex/json_schema 等确定性规则而非 LLM 评判。历史以本地 SQLite 存储，省略原始提示与响应，无遥测与托管面板。面向在生产中消费 LLM API 的开发团队与 GitHub 工作流用户。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- check/monitor 双工作流：PR 回归检查与定时漂移探测
- 确定性断言（regex、json_schema、延迟、成本阈值），不使用 LLM 评判
- 支持 OpenAI 兼容端点、Anthropic、Ollama 与本地 Mock 提供商
- 本地 SQLite 存储，省略原始提示与响应

## 适用场景

- 在 CI 中防止提示词或配置变更破坏既有行为契约
- 定时探测发现提供商静默更新模型导致的漂移
- 从真实流量 capture/learn 生成回归测试场景
- 本地运行 Ollama 模型的开发者监控行为变化

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L10: PromptDrift is a Git-native, privacy-conscious CLI and GitHub Action that detects behavioral regression and model d
> L68: 1. **`check` mode (PRs):** *Did the repository change?* Run this in CI on Pull Requests to ensure your intentional 
> L99: - **OpenAI-Compatible:** Supports the text-response Chat Completions API. Set `base_url` for proxies, local inferen

## 星数曲线

```mermaid
xychart-beta
    title "tanveer-arch/promptdrift 星数(近 8 点)"
    x-axis ["2026-12-16", "2026-12-20", "2026-12-22", "2026-12-25", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 9 --> 19
    line [10, 11, 12, 13, 15, 17, 18, 18]
```

2026-12-16 10 → 2027-01-01 18（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `1bc986bf01e6` · [字段定义](../../DATASET.md)*
