# peg/rampart

⭐ 93 · Go · Apache-2.0 · 推送 2026-11-29 · [GitHub](https://github.com/peg/rampart) · [官网](https://rampart.sh) · 个人维护

**本地模型编码 agent 的安全护栏：先审后放操作**

Rampart 面向在本地模型上运行的编码 agent：agent 读取文件、执行命令、访问网络前，先按本机 YAML 规则对每个动作判定 deny/ask/allow，无需模型调用、不发送流量，并保留决策日志（rampart log）。launch 命令安装钩子、验证拦截有效后再启动 agent，支持 claude/codex/opencode 等客户端经 Ollama、llama.cpp、LM Studio 接入本地模型。README 明确其不是沙箱，仅能看到钩子报告的内容。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 动作级三态判定：deny/ask/allow，规则为本机 YAML
- launch 安装钩子并先验证拦截有效再启动 agent
- 决策实时日志 rampart log --follow
- 通过 --base-url 对接 llama.cpp / LM Studio 等本地后端

## 适用场景

- 让编码 agent 读本地文件时拦截私钥等敏感凭据访问
- 生产环境变更命令（如 kubectl apply）执行前需人工确认
- 审计 agent 在本机的文件、命令与网络操作记录

## 场景标签

`编码 Agent` `网络安全` · 领域:编码与开发

## 证据(README 行号)

> L3: **Guardrails for AI agents running on local models.**
> L14: checks each action the agent reports before it runs and answers **deny**, **ask** or **allow**,
> L40: agent on your model through Ollama. It works the same for `codex` and

## 星数曲线

```mermaid
xychart-beta
    title "peg/rampart 星数(近 4 点)"
    x-axis ["2026-10-28", "2026-11-08", "2026-11-22", "2026-11-30"]
    y-axis "stars" 90 --> 94
    line [91, 92, 93, 93]
```

2026-10-28 91 → 2026-11-30 93（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `00761b729368` · [字段定义](../../DATASET.md)*
