# Oaklight/llm-rosetta

⭐ 101 · Python · NOASSERTION · 推送 2026-12-03 · [GitHub](https://github.com/Oaklight/llm-rosetta) · [官网](https://llm-rosetta.readthedocs.io) · 个人维护 · 中文 README

**多格式 LLM API 网关与转换库：OpenAI/Anthropic/Google 格式互转**

以中心中间表示（IR）实现 LLM API 线格式之间的双向转换，覆盖请求、响应、流式分块与工具调用；提供三个使用层级（原始转换器、单调用管线 convert()、自托管网关）。网关按模型名路由，内置密钥轮换、加权轮询、故障转移、限流、请求日志与管理控制台；上游凭证与配置保留在用户自己的部署中。Python 3.11+ 核心无第三方运行时依赖，转换可能有损并以警告形式报告。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 hub-and-spoke IR 的任意格式对双向转换，含流式有状态转换
- 网关支持加权轮询/亲和路由、密钥轮换、failover、限流与管理控制台
- Python 3.11+ 零第三方核心依赖；嵌入/重排/决策格式均有覆盖
- provider shim 记录上游字段差异，转换损失以警告报告而非静默丢弃

## 适用场景

- 让 Claude Code、Codex CLI 等客户端访问不支持其方言的上游
- 在自托管网关后统一持有各家 API 凭证与路由配置
- 会话中途切换模型供应商时转换已有对话记录
- 以 IR 作为应用内会话历史与编排状态的存储格式

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L21: Representation (IR). Use it as a Python library, or run the self-hosted gateway
> L98: |**Entry point**|`tool_ops`, `transforms`, `capabilities`|`ChatCompletionsConverter()`|`convert()` / `ConversionPip
> L165: llm-rosetta-gateway          # serves http://localhost:8765

## 星数曲线

```mermaid
xychart-beta
    title "Oaklight/llm-rosetta 星数(近 13 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-21", "2026-11-25", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 91 --> 104
    line [94, 92, 95, 97, 99, 100, 103, 102, 101, 102, 100, 101, 101]
```

2026-11-02 94 → 2026-12-05 101（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `d8bc443fd47b` · [字段定义](../../DATASET.md)*
