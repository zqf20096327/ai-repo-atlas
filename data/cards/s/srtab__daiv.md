# srtab/daiv

⭐ 41 · Python · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/srtab/daiv) · [官网](https://daivagent.com) · 个人维护

**自托管的 GitLab/GitHub 编码 agent：issue 变 merge request**

DAIV 是一个开源、可自托管的 AI 编码 agent，接入 GitLab 与 GitHub：读取打标 issue 生成实现计划，经用户批准后打开 merge request；回复评审评论、修复失败的 CI 流水线，并支持 /plan、/code-review 等斜杠命令。基于 Deep Agents（LangGraph）构建，带子 agent、Docker 沙箱与网络出口白名单，MCP 端点可对接编辑器，另有可选 dashboard 管理会话与定时任务。需配置至少一个 LLM provider 密钥，Docker Compose 快速启动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- issue→计划→merge request 全流程在 Git/GitHub 线程内完成
- 每个任务在可定义网络出口的隔离 Docker 沙箱中执行
- MCP 端点对接 Claude Code、Cursor、Codex CLI
- 支持 OpenRouter、Anthropic、OpenAI、Google 及自托管 OpenAI 兼容服务器（vLLM、llama.cpp、LiteLLM）

## 适用场景

- 把带标签的 issue 自动转成实现代码的 merge request
- 在 merge request 线程中自动回复评审意见并修复 CI
- 按 cron 计划运行依赖审计、代码质量扫描等定时任务
- 在自己服务器上以选定模型和网络规则运行编码 agent

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L4:  Open-source, self-hosted SWE agents for GitLab &amp; GitHub
> L23: DAIV (pronounced "dive", from *dev* + *AI*) is an open-source, self-hosted AI coding agent for GitLab and GitHub th
> L94: - **LLM providers** — run on OpenRouter, Anthropic, OpenAI, or Google, or on your own OpenAI-compatible server (vLL

## 星数曲线

```mermaid
xychart-beta
    title "srtab/daiv 星数(近 10 点)"
    x-axis ["2026-12-04", "2026-12-10", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-30", "2027-01-02"]
    y-axis "stars" 31 --> 42
    line [32, 33, 34, 35, 37, 38, 39, 40, 41, 41]
```

2026-12-04 32 → 2027-01-02 41（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `378e7f94e856` · [字段定义](../../DATASET.md)*
