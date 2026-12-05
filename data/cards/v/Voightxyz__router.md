# Voightxyz/router

⭐ 6 · TypeScript · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/Voightxyz/router) · [官网](https://voight.xyz/router) · 个人维护

**LLM 网关路由器：让各类 coding agent 接入任意 OpenAI 兼容模型**

位于客户端与模型之间的路由/网关：把 Anthropic Messages 与 OpenAI Responses 请求翻译为 Chat Completions 并按调用方格式返回，包含流式、工具调用与图片；修复开源模型损坏的工具调用参数（JSON 语法与 schema 不匹配），支持多上游 fallback 与 OpenRouter 兼容的 /api/v1 路径。凭 npx、容器镜像、单文件二进制或库方式运行，零运行时依赖；不存储内容，仅内存中转。不支持 PDF/文件文档，previous_response_id 被拒绝。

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

- 双向格式翻译：Anthropic Messages / OpenAI Responses ↔ Chat Completions，含流式与工具调用
- 工具调用参数修复：JSON 语法错误与 schema 不匹配值，按可验证范围保守修复
- 多上游 fallback 与 OpenRouter 兼容请求形状（models 数组、provider 偏好、usage 等）
- npx / 容器 / 单文件二进制 / Node 库四种运行方式，附 SBOM 与构建溯源

## 适用场景

- 让只讲 Anthropic 或 OpenAI API 的 coding agent 使用自托管的开源模型
- 在多个上游之间配置失败自动切换
- 为开源模型的损坏工具调用提供修复层
- 将网关嵌入自有 Node 服务统一接入模型

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L12: **Coding agents and AI apps are tied to one API format, and open models often break their tool calls.** Voight Rout
> L14: - **Format translation, both ways.** Anthropic Messages or the OpenAI Responses API in, OpenAI Chat Completions to 
> L18: - **Runs anywhere.** With `npx`, a container image or a single-file binary, or as a library in your own gateway. Ze

## 星数曲线

```mermaid
xychart-beta
    title "Voightxyz/router 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-05"]
    y-axis "stars" 3 --> 7
    line [4, 6, 6]
```

2026-12-02 4 → 2026-12-05 6（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 mid · 依据 README sha `d657eb112017` · [字段定义](../../DATASET.md)*
