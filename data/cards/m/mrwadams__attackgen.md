# mrwadams/attackgen

⭐ 1,280 · Python · GPL-3.0 · 推送 2026-12-02 · [GitHub](https://github.com/mrwadams/attackgen) · 个人维护

**安全团队用 LLM 生成定制化事件响应演练场景的工具**

面向安全从业者的事件响应测试工具：基于用户选择的威胁组织、AI 攻击案例与组织规模/行业信息，结合 MITRE ATT&CK（企业/ICS）与 ATLAS 框架生成演练场景，输出 Markdown 场景、检测与响应报告及 ATT&CK Navigator layer。提供聊天助手修改场景、MCP server、多提供商路由（经 LiteLLM 封装）、.env 凭据管理与 Docker 部署，需 Python 3.11+。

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

- 基于 ATT&CK/ATLAS 框架与威胁组织选择生成定制场景
- 支持 AI 内部威胁场景与 AI 增强对手、紫队叙事选项
- 多 LLM 提供商经 LiteLLM 统一路由，含自定义 OpenAI 兼容端点
- 提供 MCP server 与攻击面检测报告/Navigator layer 下载

## 适用场景

- 为紫队演练生成针对性的事件响应桌面推演场景
- 针对组织行业与规模定制安全演练内容
- 通过 ATT&CK Navigator 查看场景涉及的技术与检测策略

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L3: AttackGen is a cybersecurity incident response testing tool that leverages the power of large language models and th
> L29: - Use the OpenAI API, Anthropic API (Claude models), Google AI API, Mistral API, Groq API, or any custom OpenAI-com

## 星数曲线

```mermaid
xychart-beta
    title "mrwadams/attackgen 星数(近 17 点)"
    x-axis ["2026-11-01", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-18", "2026-11-21", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-03", "2026-12-04"]
    y-axis "stars" 1252 --> 1282
    line [1258, 1254, 1257, 1262, 1268, 1270, 1273, 1274, 1275, 1276, 1275, 1276, 1277, 1278, 1279, 1280, 1280]
```

2026-11-01 1,258 → 2026-12-04 1,280（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `0ad32dec0293` · [字段定义](../../DATASET.md)*
