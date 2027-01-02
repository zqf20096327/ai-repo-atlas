# dipjyotimetia/JARVIS

⭐ 14 · Go · MIT · 推送 2026-11-18 · [GitHub](https://github.com/dipjyotimetia/JARVIS) · 个人维护

**给 API 测试者的 GenAI CLI：生成测试数据/场景并分析失败**

Go 编写的命令行 API 测试助手：从 OpenAPI 规范生成测试数据与测试场景，分析失败原因，并通过代理记录流量、检查 TLS 与 OpenAPI 校验。LLM 调用经统一的 pkg/engine/llm 通道，用 LLM_PROVIDER 在 openai、anthropic、google、ollama 间切换，支持 LLM_MODEL 覆盖默认模型、LLM_BASE_URL 指向自定义端点。安装方式为下载平台二进制或从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从 OpenAPI 规范生成测试数据（可指定数量）与测试场景
- 失败分析命令按条数限制输出分析结果
- 代理记录流量、TLS 证书生成与 OpenAPI 校验的流量检查
- 多 LLM 提供商统一接入，支持自定义端点与本地 Ollama

## 适用场景

- 根据已有 OpenAPI 规范批量生成测试数据与测试场景
- 测试失败后用 AI 分析失败原因
- 录制并检查 API 流量，验证是否符合 OpenAPI 规范

## 场景标签

 · 领域:软件测试/开发工具

## 证据(README 行号)

> L3: AI-powered CLI for API testing: generate test data and scenarios from OpenAPI, analyse failures, and inspect traffic
> L33: Generation and failure analysis call one LLM through `pkg/engine/llm`. Set `LLM_PROVIDER` to `openai`, `anthropic`,

## 星数曲线

```mermaid
xychart-beta
    title "dipjyotimetia/JARVIS 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 13 --> 15
    line [14, 14]
```

2026-12-04 14 → 2027-01-02 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `f997e9760594` · [字段定义](../../DATASET.md)*
