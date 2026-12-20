# misospace/pr-reviewer-action

⭐ 22 · TypeScript · AGPL-3.0 · 推送 2026-12-19 · [GitHub](https://github.com/misospace/pr-reviewer-action) · 组织维护

**供开发者在 CI 中对 PR 运行 AI 代码审查的 GitHub Action**

以可复用 GitHub Action 形式发布的 PR 审查工具：每个 PR 在一个已验证 head 上被审查，单个模型审查者通过有界只读工具循环（读文件、grep、git 历史、GitHub API、白名单网页）收集证据，确定性检查负责引文落地与政策执行，最终产出原生 review 或置顶评论。支持 OpenAI/Anthropic 兼容端点（云端或自托管），支持 GitHub、Forgejo（1.4.x）与实验性 Tangled 平台。不变 diff 跳过模型调用，许可证为 AGPL-3.0-only。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地模型优先：ollama、llama.cpp、vLLM、LiteLLM 或任意 OpenAI/Anthropic 兼容端点，可配 fallback 模型
- 原生工具循环自行收集证据：文件读取、grep、git 历史、GitHub API 与白名单网页
- 不变 diff 直接跳过模型调用并沿用先前结论
- 支持 GitHub、Forgejo 与实验性 Tangled 三个代码托管平台

## 适用场景

- 在 GitHub Actions 工作流中自动审查每个 pull request
- 用自托管模型（如 llama.cpp/ollama）做内网 CI 代码审查
- 在 Forgejo 实例上为 PR 生成 AI 审查意见

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L3: **AI pull request reviews with any OpenAI- or Anthropic-compatible model — cloud or self-hosted.**
> L15: The action reviews each pull request at one verified head. One model reviewer examines the change through a bounded
> L19: - 🏠 **Local-model-first**: ollama, llama.cpp, vLLM, LiteLLM, or any OpenAI/Anthropic-compatible endpoint, with an o

## 星数曲线

```mermaid
xychart-beta
    title "misospace/pr-reviewer-action 星数(近 3 点)"
    x-axis ["2026-11-21", "2026-11-23", "2026-12-20"]
    y-axis "stars" 20 --> 23
    line [21, 22, 22]
```

2026-11-21 21 → 2026-12-20 22（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `f88d971a6076` · [字段定义](../../DATASET.md)*
