# leifdavisson/agentpot

⭐ 15 · Python · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/leifdavisson/agentpot) · [官网](https://leifdavisson.github.io/agentpot/) · 个人维护

**面向 T-Pot 的 AI/MCP/LLM 服务防御型蜜罐**

为 Telekom Security T-Pot 与企业 SOC 团队提供的纯被动蜜罐：在 6 个常见 AI 服务端口上呈现 MCP 端点、Ollama、OpenAI 兼容网关、LiteLLM、Open WebUI、n8n、vLLM、Triton、ChromaDB、Qdrant 等低交互诱饵，将访问分类为 signal_tier、intent_verdict、attacker_persona 与 exploit_class，输出 ECS 兼容 JSONL 遥测，附带 Logstash 配置、26 面板 Kibana 仪表盘与 Suricata 规则。零 hack-back 设计，纯 Python 标准库实现，防御侧不调用任何 LLM API。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 6 端口协议级 AI 服务诱饵（HTTP/1.1 与 RFC 6455 WebSocket）
- 四级分类体系：signal_tier / intent_verdict / attacker_persona / exploit_class
- 纯 Python 3 stdlib，0 pip 依赖，防御侧 0 LLM 调用
- 非 root、只读根文件系统、cap_drop ALL 的加固容器部署

## 适用场景

- 在 T-Pot 部署中观测针对 AI/MCP 服务的扫描与探测
- 区分互联网背景噪音与定向凭据收集、agent 攻击活动
- 通过 ELK/Kibana 与 Suricata 集成做安全告警分析

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L12: **AgentPot** is a lightweight, strictly passive honeypot built for Telekom Security T-Pot and enterprise SOC teams.
> L18: > Unlike active counter-exploitation projects such as ArtexPot, **AgentPot is 100% passive and defensive**:

## 星数曲线

```mermaid
xychart-beta
    title "leifdavisson/agentpot 星数(近 2 点)"
    x-axis ["2026-12-21", "2027-01-02"]
    y-axis "stars" 14 --> 16
    line [15, 15]
```

2026-12-21 15 → 2027-01-02 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `c78651382b93` · [字段定义](../../DATASET.md)*
