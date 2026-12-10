# kristopolous/dyva

⭐ 36 · Python · MIT · 推送 2026-12-10 · [GitHub](https://github.com/kristopolous/dyva) · [官网](https://9ol.es/11434) · 个人维护

**路由到公网开放 AI 服务器的动态代理，统一接口调用**

Dyva 是一个动态代理，通过安全搜索引擎（Shodan、ZoomEye 等）发现公网上的 LLM 及图像/视频/语音服务器并路由调用，提供文本生成、嵌入、视觉、工具调用、图像生成与编辑、视频生成、TTS 和音乐生成的统一接口。核心机制是模型查询语法（按名称、大小、发布日期切片与回退），兼容 ollama/OpenAI/Anthropic API。带前端聊天界面、honeypot 检测与 failover；可能被 CDN 临时封禁（约 4 天）。支持 Linux/Windows/macOS/Android 运行，内存占用低于 300MB。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 兼容 ollama/OpenAI/Anthropic API 的统一路由接口
- 模型查询语法：按名称、大小、发布日期切片与回退（如 qwen>2026>10gb,gemma4）
- 多源主机发现（Shodan/ZoomEye/Censys 等）与 honeypot 检测、failover
- 统一支持文本、嵌入、图像/视频生成、TTS、音乐生成等任务

## 适用场景

- 用统一 API 访问分散的公网开放 AI 服务器
- 在编码助手或桌面 agent 中替代本地 ollama 端点
- 通过查询语法按规模和版本筛选可用模型池
- 仅用自有主机列表搭建企业内部路由

## 场景标签

`图像生成` `视频生成` `语音合成` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L15: **Dyva** is a dynamic proxy that routes to open AI tech such as LLM servers, found on security search engines.¹
> L21: It's ollama, OpenAI, and Anthropic compatible so you can use it in coding harnesses, desktop agents like hermes, or
> L52: The varieties of models and heterogeneity of installations are unified through a model query syntax which allows an

## 星数曲线

```mermaid
xychart-beta
    title "kristopolous/dyva 星数(近 5 点)"
    x-axis ["2026-11-11", "2026-11-19", "2026-11-21", "2026-11-26", "2026-12-10"]
    y-axis "stars" 31 --> 37
    line [32, 33, 34, 36, 36]
```

2026-11-11 32 → 2026-12-10 36（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `16b87c8540fd` · [字段定义](../../DATASET.md)*
