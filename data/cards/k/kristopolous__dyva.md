# kristopolous/dyva

⭐ 36 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/kristopolous/dyva) · [官网](https://9ol.es/11434) · 个人维护

**路由到公网开放 AI 服务器的动态代理，统一接口调用**

Dyva 是一个动态代理，将通过安全搜索引擎发现的 LLM 服务器等开放 AI 主机汇聚为一个池，以统一接口提供文本生成、embeddings、视觉、工具调用、图像/视频/TTS/音乐生成等能力。兼容 Ollama、OpenAI、Anthropic 三种接口，可接入编码工具或桌面 agent。核心机制是模型查询语法（glob、日期/大小谓词、逗号回退、竖线池化），并内置 honeypot 检测与测试探针。README 注明运行时可能触发 CDN 临时封禁，也支持禁用公共调查只用自有主机列表。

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

- 兼容 Ollama/OpenAI/Anthropic 接口的动态路由代理
- 模型查询语法：glob、回退、池化、按大小/日期切片
- 内置 honeypot 检测与探测测试工具
- 提供演示服务器，无需 API key 与安装即可连接

## 适用场景

- 为编码工具或桌面 agent 提供无需注册的模型接入地址
- 将自有基础设施主机与公网开放主机统一编排调用
- 按模型大小、发布日期等条件筛选可用模型池

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L21: **Dyva** is a dynamic proxy that routes to open AI tech such as LLM servers, found on security search engines.¹
> L27: It's ollama, OpenAI, and Anthropic compatible so you can use it in coding harnesses, desktop agents like hermes, or

## 星数曲线

```mermaid
xychart-beta
    title "kristopolous/dyva 星数(近 4 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-26", "2026-12-19"]
    y-axis "stars" 32 --> 37
    line [33, 34, 36, 36]
```

2026-11-20 33 → 2026-12-19 36（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `69852b457162` · [字段定义](../../DATASET.md)*
