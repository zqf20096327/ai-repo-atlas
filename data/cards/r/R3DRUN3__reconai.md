# R3DRUN3/reconai

⭐ 13 · Python · Unlicense · 推送 2026-11-27 · [GitHub](https://github.com/R3DRUN3/reconai) · 个人维护

**容器化侦察扫描 API：LLM 代理调用授权工具并生成报告**

reconai 是一个带 API 与 LLM agent 的 Kali 容器：用户 POST 目标，agent 按白名单对目标运行允许的非侵入工具（默认 nuclei/gobuster/wpscan/nmap），返回 JSON 结果与 Markdown 报告。范围校验在代码层强制执行，禁止 shell 访问、多 agent 循环与漏洞利用；每次扫描限 30 次 LLM 调用，支持批量最多 50 个并发扫描。部署方式为 Docker，配置经 .env 环境变量完成。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Unlicense |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一 agent + 工具白名单，非侵入 flag 运行，范围在每个调用中代码强制
- REST API 支持单次与批量（≤50）扫描，输出 Markdown 报告
- 兼容任何支持 tool calling 的 OpenAI 兼容 API（OpenAI、Azure、vLLM、Ollama、LiteLLM）
- SCOPE_ALLOWLIST 域名/CIDR 白名单与并发数、步数、超时配置

## 适用场景

- 每晚用 cron 或 CI 对自有域名做持续边界检查并对比报告
- 新子域名上线后快速确认实际暴露面
- 一次 HTTP 调用替代多个工具封装做轻量扫描
- 批量提交多个授权目标并行侦察

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L12: reconai is a small Kali container with an API and an LLM agent inside.
> L13: You POST a target, the agent runs a handful of authorized tools against the target, and you get back a JSON result 
> L46: reconai works with any OpenAI-compatible API that supports tool calling (OpenAI, Azure Foundry, vLLM, Ollama, LiteL

## 星数曲线

```mermaid
xychart-beta
    title "R3DRUN3/reconai 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-31"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-12-02 13 → 2026-12-31 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `dd1f4c6b5d63` · [字段定义](../../DATASET.md)*
