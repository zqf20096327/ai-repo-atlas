# makecindy/cindy-official-plugins

⭐ 44 · JavaScript · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/makecindy/cindy-official-plugins) · 组织维护 · 中文 README

**Cindy 插件市场官方插件源码仓与插件贡献/审核流程**

存放 Cindy 插件市场全部官方插件（Ghost）的源码，提供 40 余个插件：接入 GitHub/GitLab/Gmail/Notion 等服务、图像生成、网页搜索、多模型任务运行（DeepSeek/Grok/Kiro harness）、模型评测与探测等。普通用户经 Cindy 客户端一键安装；插件开发者可按贡献流程提交 PR，经 CI 校验、Greptile 与 Codex 自动审查及分级审核后，合入 main 即自动提交 Global Plugin Platform，批准后上架。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 收录 40+ 官方插件：服务集成、图像/视频生成、模型评测与探测等
- 合入 main 自动提交 Global Plugin Platform，批准后上架
- 分级审核（L1 常规/L2 边界/L3 治理）与沙箱、密钥注入等安全原则
- 要求四语言本地化（zh-CN/en/ja/ko）与 DCO 签署提交

## 适用场景

- 在 Cindy 客户端一键安装官方插件扩展能力
- 为 Cindy 开发并提交自己的插件上架市场
- 接入 Gmail/Notion/钉钉/企微等服务到 Agent 工作流
- 用 Eval Lab 对模型做真实项目评测

## 场景标签

`工作流自动化` `模型评测` `图像生成` `视频生成` · 领域:效率与自动化

## 证据(README 行号)

> L14: This is the source for every official plugin (Ghost) in the
> L22:  CN package submission has been removed. Merging to `main` automatically submits
> L73: ||AgentCompass|`agentcompass`|Hands independent work to the model that fits it: a model profiles the task through C

## 星数曲线

```mermaid
xychart-beta
    title "makecindy/cindy-official-plugins 星数(近 9 点)"
    x-axis ["2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-09", "2026-12-10", "2026-12-24", "2026-12-25"]
    y-axis "stars" 35 --> 45
    line [36, 38, 39, 40, 41, 42, 43, 44, 44]
```

2026-11-26 36 → 2026-12-25 44（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `5db15389328d` · [字段定义](../../DATASET.md)*
