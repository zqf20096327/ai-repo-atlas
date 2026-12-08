# openwt-vn/owlet-lens

⭐ 41 · JavaScript · Apache-2.0 · 推送 2026-12-01 · [GitHub](https://github.com/openwt-vn/owlet-lens) · [官网](https://openwt.vn/open-source/owlet-lens/) · 组织维护

**给 PR 做 AI 代码评审的 CI 机器人：回复即关线程**

以 GitHub Action、GitLab CI、Bitbucket Pipelines 等流水线步骤运行的 AI 代码评审工具：将发现以行内评审线程发布，读取开发者的回复并判定 fixed/won't fix/still open，修复后自动关闭线程，回归时重开，并维护一条实时更新的汇总评论；团队持续驳回的发现可被整理为编码规范规则提案 PR。通过 npm 分发（npx 直接运行），LLM key 由用户自备，支持 Anthropic、Gemini、DeepSeek、OpenRouter 及任意 OpenAI 兼容端点（含本地模型），无自有服务器与数据库。不支持 Bitbucket Server/Data Center。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 评审线程读取回复并自动关闭/重开，线程列表与代码保持一致
- 支持 Anthropic/Gemini/DeepSeek/OpenRouter/任意 OpenAI 兼容端点（含本地模型）
- 被驳回的发现可转化为编码规范规则提案 PR
- 代码发送前对密钥类文本做模式匹配脱敏

## 适用场景

- 在 GitHub/GitLab/Bitbucket/Azure DevOps 的 PR 流水线中自动做 AI 代码评审
- 团队希望评审发现随修复自动闭环而不是留下过期评论
- 用自备 LLM key（含本地模型）在自有 CI 中运行代码评审

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L3:  The AI code reviewer that reads your replies and closes its own threads.
> L26: - **It runs where you are.** GitHub, GitLab, Bitbucket Cloud and Azure DevOps. Your own LLM key, including local mo

## 星数曲线

```mermaid
xychart-beta
    title "openwt-vn/owlet-lens 星数(近 11 点)"
    x-axis ["2026-11-10", "2026-11-12", "2026-11-13", "2026-11-16", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-12-02", "2026-12-08"]
    y-axis "stars" 2 --> 44
    line [5, 6, 23, 25, 26, 29, 31, 32, 33, 41, 41]
```

2026-11-10 5 → 2026-12-08 41（+36）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `c7e7941b09cb` · [字段定义](../../DATASET.md)*
