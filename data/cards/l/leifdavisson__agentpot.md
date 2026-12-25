# leifdavisson/agentpot

⭐ 15 · Python · AGPL-3.0 · 推送 2026-12-23 · [GitHub](https://github.com/leifdavisson/agentpot) · [官网](https://leifdavisson.github.io/agentpot/) · 个人维护

**面向 T-Pot 的纯防御型 AI/MCP/LLM 蜜罐**

为 Telekom Security T-Pot 与企业 SOC 团队提供的被动蜜罐，以低交互方式模拟常见暴露的 AI 基础设施端口（MCP 端点、Ollama、OpenAI 兼容网关、LiteLLM、Open WebUI、n8n、OpenClaw、vLLM、Triton、ChromaDB、Qdrant）。将流量分类为三级 signal_tier、四态 intent_verdict、attacker_persona 与 6 类 exploit_class，输出 ECS 兼容 JSONL 遥测，配套 Logstash/Kibana 配置与 Suricata 规则。纯 Python 3 标准库实现，无 defender 侧 LLM 调用，非 root、只读根文件系统等硬化运行时。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 模拟 11 类 AI/MCP/LLM 服务，监听 6 个常见端口
- 三级信号分层、四态意图判定、6 类 exploit_class 威胁分类
- 纯 Python 标准库运行（<30 MiB RSS，0 defender 侧 LLM API 成本）
- 自带 Logstash 摄入配置、26 面板 Kibana 仪表盘与 Suricata 规则

## 适用场景

- 观察谁在扫描和探测互联网上的 AI 服务
- 在 T-Pot 部署中区分背景噪音与针对性 AI 攻击
- SOC 中以低资源成本收集 MCP/LLM 攻击遥测

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L12: **AgentPot** is a lightweight, strictly passive honeypot built for Telekom Security T-Pot and enterprise SOC teams.
> L27: - **Signal Over Noise:** Classifies incoming activity into a normalized `signal_tier` (`tier1_confirmed_ai`, `tier2

## 星数曲线

```mermaid
xychart-beta
    title "leifdavisson/agentpot 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-25"]
    y-axis "stars" 14 --> 16
    line [15, 15]
```

2026-12-21 15 → 2026-12-25 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `8ac0d0d0fdc0` · [字段定义](../../DATASET.md)*
