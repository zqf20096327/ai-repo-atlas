# eidonix-ai/go-llm-proxy

⭐ 45 · Go · MIT · 推送 2026-12-17 · [GitHub](https://github.com/eidonix-ai/go-llm-proxy) · [官网](https://go-llm-proxy.com) · 组织维护 · 中文 README

**为编码助手与 agent 接入本地/上游模型的单二进制 LLM 代理**

用 Go 编写的单二进制代理，在 Anthropic Messages、OpenAI Responses、Chat Completions、AWS Converse 等协议间双向自动翻译，把本地 GPU 服务器、云 API 与第三方提供方聚合到单一端点。附加本地后端缺失的工具：Tavily/Brave 网络搜索注入、视觉模型图像描述管道、PDF 文本抽取与 PaddleOCR 版面解析、Whisper 音频路由、Qdrant 向量库代理。提供按 key 的模型限制与代理密钥签发、SQLite 用量记录与 Web 面板、配置热重载、限速与 SSRF 防护。面向自托管模型或使用上游安全供应商的团队与 homelab 用户。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 在 Anthropic/OpenAI/Bedrock Converse 等协议间双向自动翻译
- 聚合多个后端到单一端点，支持按 key 的模型限制管理
- 代理侧补齐网搜（Tavily/Brave）、视觉描述、PDF/OCR、TTS 能力
- SQLite 用量日志、Web 仪表盘、配置热重载

## 适用场景

- 自托管模型时让 Claude Code、Codex 等编码助手直接可用
- 按规划/实现/视觉分工路由到不同模型
- 为团队自助签发带权限限制的 API key 并审计用量
- 给纯文本模型透明补齐图像与扫描文档处理

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: A single-binary LLM proxy that connects coding assistants and AI agents to local and upstream models. Translates bet
> L13: - **Protocol translation** — Claude Code speaks Anthropic Messages. Codex speaks OpenAI Responses. Your vLLM speaks

## 星数曲线

```mermaid
xychart-beta
    title "eidonix-ai/go-llm-proxy 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-23", "2026-12-26"]
    y-axis "stars" 43 --> 46
    line [44, 45, 45]
```

2026-12-03 44 → 2026-12-26 45（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `e4b687a17afc` · [字段定义](../../DATASET.md)*
