# pherritelabs/triagewall

⭐ 15 · Python · AGPL-3.0 · 推送 2026-12-14 · [GitHub](https://github.com/pherritelabs/triagewall) · [官网](https://triagewall.io) · 个人维护

**为自托管 SOC 用本地 LLM 分诊安全告警**

TriageWall 面向自托管安全团队与 homelab 运维者，为 Suricata 和 Wazuh 告警提供本地分诊层：确定性策略处理重复噪音，残余长尾交给本地 Ollama 模型（默认 Foundation-Sec-8B GGUF）审查，最终决策保留给操作员。对传感器只读，不拦截流量或自动响应；告警证据与推理留在本地硬件。以 Docker Compose 部署，SQLite 存储决策与审计历史，配置写入默认关闭、需 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 两级本地分类：微秒级确定性策略 + 本地 Ollama 模型处理长尾
- Suricata 与 Wazuh 统一审查队列，保留来源与网络上下文
- 对传感器只读，不做拦截、改规则或自动响应
- 版本化操作员配置：草稿/验证/预览/激活/回滚与审计历史

## 适用场景

- homelab/小型环境在不上传告警证据的前提下降低告警噪音
- 自托管 SOC 为 Suricata/Wazuh 建立统一分诊队列
- 分析员按来源调查重复活动与相关证据

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L5: > Local-first AI alert triage for Suricata and Wazuh.
> L29: operator with a prioritization problem. TriageWall adds a local decision layer:
> L44:  microseconds and send only the residual long tail to a local Ollama model.

## 星数曲线

```mermaid
xychart-beta
    title "pherritelabs/triagewall 星数(近 2 点)"
    x-axis ["2026-12-16", "2026-12-21"]
    y-axis "stars" 14 --> 16
    line [15, 15]
```

2026-12-16 15 → 2026-12-21 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `04d590783aac` · [字段定义](../../DATASET.md)*
