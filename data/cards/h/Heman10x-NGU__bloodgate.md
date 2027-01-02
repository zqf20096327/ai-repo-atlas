# Heman10x-NGU/bloodgate

⭐ 7 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/Heman10x-NGU/bloodgate) · 个人维护

**读取 LiteLLM 配置的 LLM 网关，以单二进制提供 OpenAI/Anthropic API**

用 Blood 语言编写的 LLM 网关，读取 LiteLLM 格式配置，在多个 provider 之前提供 OpenAI 与 Anthropic 格式 API（含流式）。支持按 weight/order 的部署路由、重试与 fallback、熔断冷却、虚拟密钥、按 key/模型的花费统计（JSON 行输出与 Prometheus 指标）。编译器证明代码不进行文件/进程/FFI 访问，配置只能从 stdin 读取，磁盘不留状态。当前为 0.1.0 实验版，TLS 包标记为未审计，仅可在 macOS 构建，Linux/Windows 未运行过，路由仅支持 simple-shuffle。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 读取 LiteLLM 配置，前置提供 OpenAI 与 Anthropic API（含流式与格式翻译）
- 1.5 MB 单二进制，无文件/进程/FFI 访问（编译器证明），配置从 stdin 读入
- 支持部署路由、重试、fallback、熔断冷却与虚拟密钥
- 输出按 key/模型的花费 JSON 行与 Prometheus 指标

## 适用场景

- 为多个 LLM provider 提供统一的 OpenAI/Anthropic 格式接入点
- 用虚拟密钥分团队管理调用并统计花费
- 在 provider 之间配置 fallback 与限流冷却

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: bloodgate is an LLM gateway that reads a LiteLLM config and serves the OpenAI and Anthropic APIs in
> L4: front of your providers, as one 1.5 MB binary. It is written in

## 星数曲线

```mermaid
xychart-beta
    title "Heman10x-NGU/bloodgate 星数(近 4 点)"
    x-axis ["2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 3 --> 8
    line [4, 6, 7, 7]
```

2026-12-30 4 → 2027-01-02 7（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `a21cfbf61c22` · [字段定义](../../DATASET.md)*
