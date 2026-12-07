# mrwadams/attackgen

⭐ 1,280 · Python · GPL-3.0 · 推送 2026-12-06 · [GitHub](https://github.com/mrwadams/attackgen) · 个人维护

**基于 LLM 与 MITRE ATT&CK 生成定制化事件响应演练场景的工具**

面向安全团队的事件响应测试工具：按用户选择的威胁行为组织、ATLAS 案例与企业自身行业/规模信息，生成定制的事件响应演练场景，支持 ATT&CK Enterprise、ICS 与 ATLAS 三种框架。提供聊天式 Assistant 修改场景、检测与响应报告、ATT&CK Navigator 层导出、Markdown 下载及 MCP server。模型接入经 LiteLLM 统一路由，支持多家 API 与自定义 OpenAI 兼容端点，提供 Docker 部署，API key 通过 .env 管理。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于威胁组织/ATLAS 案例生成定制事件响应场景，支持 ATT&CK Enterprise/ICS/ATLAS 框架
- 多 Provider 经 LiteLLM 统一路由，含 Ollama 等自定义 OpenAI 兼容端点
- MCP server 暴露 kill chain、检测报告与场景生成能力
- 提供 Docker 镜像部署与 LangSmith 可选集成

## 适用场景

- 为桌面推演准备定制的事件响应演练场景
- 针对 AI/ML 特定攻击模式做 purple-team 练习
- 为场景中的 ATT&CK 技术生成检测策略与缓解清单

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L3: AttackGen is a cybersecurity incident response testing tool that leverages the power of large language models and th
> L29: - Use the OpenAI API, Anthropic API (Claude models), Google AI API, Mistral API, Groq API, or any custom OpenAI-com

## 星数曲线

```mermaid
xychart-beta
    title "mrwadams/attackgen 星数(近 16 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-18", "2026-11-21", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-03", "2026-12-07"]
    y-axis "stars" 1252 --> 1282
    line [1254, 1257, 1262, 1268, 1270, 1273, 1274, 1275, 1276, 1275, 1276, 1277, 1278, 1279, 1280, 1280]
```

2026-11-07 1,254 → 2026-12-07 1,280（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `07b4578ebee9` · [字段定义](../../DATASET.md)*
