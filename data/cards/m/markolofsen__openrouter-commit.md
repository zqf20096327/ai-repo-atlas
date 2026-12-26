# markolofsen/openrouter-commit

⭐ 23 · TypeScript · MIT · 推送 2026-12-08 · [GitHub](https://github.com/markolofsen/openrouter-commit) · [官网](https://www.npmjs.com/package/orcommit) · 组织维护

**用 LLM 为暂存 diff 生成规范化 git 提交信息的 CLI**

命令行工具：读取 git 暂存区的 diff，先用 Gitleaks 扫描密钥（发现即阻止提交），再将 diff 发送给配置的 AI 提供商，以 schema 约束的 JSON 返回结构化提交信息，用户可确认、带反馈重生成或编辑后提交。支持 OpenRouter、OpenAI、本地 Ollama 及任意 OpenAI 兼容端点作为自定义提供商；大 diff 自动分块，提交信息按仓库缓存避免重复计费。npm 全局安装，MIT 许可，由 Reforms.ai 维护并提供商业支持。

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

- 提交前用 Gitleaks 扫描暂存 diff，发现密钥即阻止提交
- 支持 OpenRouter、OpenAI、Ollama 及任意 OpenAI 兼容自定义端点
- schema 约束 JSON 返回结构化提交信息，可确认/重生成/编辑
- 大 diff 自动分块，提交信息按仓库缓存

## 适用场景

- 为暂存改动快速生成 Conventional Commit 格式的提交信息
- 提交前拦截 API key 等敏感信息防止泄入 git 历史
- 通过自定义 provider 接入内部或本地 OpenAI 兼容模型

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L12: ORCommit reads your staged diff and writes a clean, Conventional Commit message for you — using OpenRouter, OpenAI,
> L68: 1. **Reads** your staged diff (`git add` first — it only looks at staged changes).

## 星数曲线

```mermaid
xychart-beta
    title "markolofsen/openrouter-commit 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 22 --> 24
    line [23, 23]
```

2026-11-27 23 → 2026-12-26 23（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `5d1bdcfa6067` · [字段定义](../../DATASET.md)*
