# blueokanna/Crabforge

⭐ 3 · Rust · NOASSERTION · 推送 2026-12-14 · [GitHub](https://github.com/blueokanna/Crabforge) · 个人维护 · 中文 README

**本地 LLM 网关：统一端点、多供应商路由与故障转移**

Crabforge 在本地暴露单一带鉴权的 HTTP 端点，客户端通过 provider/model 或 group/name ID 选择上游模型；接受 OpenAI Chat Completions/Responses、Anthropic Messages 与 Gemini API 协议并在协议间翻译请求。路由组支持顺序、轮询、加权、配额、价格等多种策略与故障转移，提供按账号的并发/队列限制、客户端密钥与预算管理。通过 Flutter 桌面控制台、Rust CLI 与 Android APK 使用；订阅账号与 GGUF 推理也在支持范围内。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一本地鉴权端点，兼容 OpenAI/Anthropic/Gemini API 并跨协议翻译
- 路由组支持 ordered/rotate/weight/配额/价格等十余种选择策略与故障转移
- 按凭证的并发与队列限制、HTTP 429 退避与订阅账号冷却管理
- Flutter 桌面控制台与 Rust CLI 共享同一网关与设置目录

## 适用场景

- 本地多个客户端共享一个稳定 API 端点，切换供应商不改配置
- 为多个上游账号配置并发、配额与故障转移策略
- 按成本或速度自动在低配与高配模型间分流请求

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L11: Crabforge exposes a single authenticated HTTP endpoint on the local machine. Clients select an upstream model by it
> L13: The gateway accepts OpenAI Chat Completions and Responses, Anthropic Messages, and Gemini Developer API requests. I

## 星数曲线

```mermaid
xychart-beta
    title "blueokanna/Crabforge 星数(近 2 点)"
    x-axis ["2026-12-14", "2026-12-22"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-14 3 → 2026-12-22 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `26a6e7b333fd` · [字段定义](../../DATASET.md)*
