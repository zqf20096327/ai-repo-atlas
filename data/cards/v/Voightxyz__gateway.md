# Voightxyz/gateway

⭐ 8 · TypeScript · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/Voightxyz/gateway) · [官网](https://voight.xyz/) · 组织维护

**给编码 Agent 与应用的 API 格式转换与模型接入网关**

本地运行的 AI 网关，介于编码 Agent/应用与模型之间：双向翻译 Anthropic Messages 与 OpenAI Responses API 到 Chat Completions，支持流式、工具调用与图片；对开源模型的破损工具调用参数做 JSON 语法与 schema 校验修复；支持多上游按优先级回退；兼容 OpenRouter 请求形态（改 base URL 即可迁移）。凭据只经内存不落盘。以 npm 包、容器镜像、单文件二进制或 Node 库形式分发。已知不支持 PDF 文档与 previous_response_id。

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

- Anthropic/OpenAI Responses ↔ Chat Completions 双向格式翻译，含流式与工具调用
- 按工具 schema 修复开源模型的破损工具调用参数（JSON 语法与类型值）
- 多上游按优先级回退；OpenRouter 请求字段兼容，改 base URL 即可切换
- 提供 voight-check 工具检测模型是否具备编码 Agent 所需能力

## 适用场景

- 让只说 OpenAI/Anthropic API 的编码 Agent 使用任意 OpenAI 兼容模型
- 用本地 Ollama/vLLM 模型跑 Claude Code、Codex CLI 等工具
- 开源模型工具调用参数频繁出错时在网关层修复
- 配置多个上游实现故障自动切换

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L14: **Coding agents and AI apps are tied to one API format, and open models often break their tool calls.** Voight Gate
> L16: - **Format translation, both ways.** Anthropic Messages or the OpenAI Responses API in, OpenAI Chat Completions to 

## 星数曲线

```mermaid
xychart-beta
    title "Voightxyz/gateway 星数(近 4 点)"
    x-axis ["2026-12-06", "2026-12-18", "2026-12-21", "2026-12-22"]
    y-axis "stars" 5 --> 9
    line [6, 7, 8, 8]
```

2026-12-06 6 → 2026-12-22 8（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `81fa07381cde` · [字段定义](../../DATASET.md)*
