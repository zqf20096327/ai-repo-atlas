# baiibayu/srouter

⭐ 64 · TypeScript · MIT · 推送 2026-11-14 · [GitHub](https://github.com/baiibayu/srouter) · [官网](https://github.com/baiibayu/srouter) · 个人维护

**自托管 AI 网关：60+ 提供商、1200+ 模型统一一个 OpenAI 兼容端点**

本地运行的 LLM 路由/网关，把 Claude Code、Cursor、Codex 等 AI 编码工具接入单一 OpenAI 兼容端点。核心机制：三层自动回退（订阅→预算→免费无密钥）、429/5xx 触发的 fallback 链重试、prompt 压缩节省 token、模型目录每日两次经 Ed25519 签名 feed 自动同步到本地 SQLite，API 密钥以 AES-256-GCM 本地加密存储。支持 Anthropic Messages、Gemini、Ollama 原生协议模拟，提供 60 语言 Web 仪表盘，可通过 npm/Docker/桌面安装包/源码运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一 /v1 OpenAI 兼容端点，聚合 ~60 提供商与 ~1,200+ 模型
- 3 层自动回退与 429/5xx 触发的 fallback 链即时重试
- prompt 压缩过滤工具输出，声明通常节省 20-40% token
- 为 20+ 编码工具提供 setup-* 自动配置生成器

## 适用场景

- 将多个 AI 编码工具统一接入一个本地端点管理配额
- 在免费/低配额提供商之间自动轮换避免 429 中断
- 自托管场景下避免把 API 密钥交给云代理

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L55: |**SDK & API Fragmentation:** Juggling 50+ incompatible SDKs, auth formats, and endpoint URLs.|**One Universal `/v1
> L207: SRouter aggregates **~60 providers** and **~1,200+ endpoints** behind one `/v1` endpoint.
> L265: Connect local models from **Ollama**, **LM Studio**, **vLLM**, or **llama.cpp** directly via the Keys page in the 

## 星数曲线

```mermaid
xychart-beta
    title "baiibayu/srouter 星数(近 10 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-20", "2026-11-27", "2026-11-30"]
    y-axis "stars" 20 --> 68
    line [26, 27, 49, 62, 24, 63, 64, 63, 64, 64]
```

2026-10-28 26 → 2026-11-30 64（+38）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `ebbe4be2ddfe` · [字段定义](../../DATASET.md)*
