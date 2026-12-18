# gitseed-dev/gitseed

⭐ 47 · Python · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/gitseed-dev/gitseed) · [官网](https://gitseed.dev) · 组织维护

**AI 编码代理的自托管控制平面：沙箱运行代理且不暴露 Git 凭据**

GitSeed 是一个自托管开源控制平面，在无 Git 凭据的沙箱容器中运行 Claude Code、Codex、Gemini CLI、Antigravity、OpenCode 等编码代理 CLI。三阶段代理架构（prepare/agent/finalize）中，只读 finalize 容器在推送前执行 blocked_paths 与密钥扫描，每个 PR 附带 Ed25519 签名的治理回执，可离线验证。提供 5 阶段 SDLC 流水线与 Fast-Track 快捷路径、3 并行模型第二意见、LiteLLM 按 run 美元上限、单用户 Personal Mode 订阅 OAuth、定时任务与 MCP Server（74 个工具）。部署方式为 Docker Compose 或 Kubernetes Helm，支持气隙环境。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 代理容器零 Git 凭据，独立只读 broker 做密钥扫描与 PR 推送
- 每个 PR 附 Ed25519 签名治理回执，可离线验证
- 5 阶段 SDLC 流水线 + Fast-Track + 最多 3 个并行模型意见
- 内置 MCP Server 提供 74 个带注解工具，LiteLLM 统一网关按 run 硬性美元上限

## 适用场景

- 让团队以受控方式运行 AI 编码代理而不交出 Git 凭据
- 为代理生成的 PR 建立可验证的审批与安全扫描记录
- 通过 LiteLLM 虚拟键限制每次代理运行的模型花费
- 在气隙/内网环境中用本地 Ollama/vLLM 运行编码代理

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L7: GitSeed is a self-hosted, open-source control plane for AI coding agents. It runs **Claude Code**, **Codex**, **Gemi
> L66: |**LiteLLM Gateway**|`http://localhost:4000`|Unified OpenAI-compatible proxy for cloud and local LLM backends with 
> L121: |**Team & Enterprise Cloud APIs (BYOK / LiteLLM)**|**Anthropic** (Claude), **OpenAI**, **Google Gemini**, **xAI (G

## 星数曲线

```mermaid
xychart-beta
    title "gitseed-dev/gitseed 星数(近 17 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 16 --> 49
    line [18, 27, 28, 29, 31, 32, 33, 34, 37, 38, 40, 41, 42, 44, 45, 47, 47]
```

2026-11-26 18 → 2026-12-18 47（+29）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `ea93b8a969f7` · [字段定义](../../DATASET.md)*
