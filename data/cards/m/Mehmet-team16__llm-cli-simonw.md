# Mehmet-team16/llm-cli-simonw

⭐ 438 · Rust · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/Mehmet-team16/llm-cli-simonw) · [官网](https://mehmet-team16.github.io/llm-cli-simonw/) · 组织维护

**给脚本开发者的 LLM 命令行工具：发提示、流式回复、打印 token 用量**

Windows 10/11 下的命令行工具，面向在定时任务和 CI 步骤中调用 LLM API 的后端工程师。通过 `simonw prompt` 发送提示，回复流式输出到 stdout，token 计数写入 stderr；支持 `--usage` 查看用量、`-o out.jsonl --json` 输出 JSONL 供 jq 等下游解析、`--dry-run` 预检参数。每个仓库可放置 `simonw.toml` 配置默认模型、温度与按 provider 命名的 profile，实现团队共享默认值。README 未给出具体安装命令，仅链接参考页。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 流式回复输出 stdout，token 用量输出 stderr，二者分离便于脚本解析
- simonw.toml 按仓库配置默认模型与多 provider profile
- --json 输出 JSONL、--dry-run 预检命令与解析后的模型
- 支持 -f 读取提示文件与 -o 写出结果文件

## 适用场景

- 在定时任务和 CI 中批量摘要日志、做日志分诊
- 迭代 prompt 文件时实时查看 token 数控制成本
- 输出 JSONL 结果供下游脚本用 jq 解析

## 场景标签

`AI 助手` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L5:  Llm Cli Simonw, prompt piping, token usage reporting, scripted LLM calls, Windows CLI tool
> L20: A backend engineer who runs batch summarization and log triage scripts against several LLM providers. Has used Llm 
> L32: I keep a small `simonw.toml` per repo with the default model, temperature, and a named profile for each provider. T

## 星数曲线

```mermaid
xychart-beta
    title "Mehmet-team16/llm-cli-simonw 星数(近 6 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 11 --> 476
    line [49, 188, 262, 374, 438, 438]
```

2026-12-24 49 → 2026-12-29 438（+389）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `a37a88662737` · [字段定义](../../DATASET.md)*
