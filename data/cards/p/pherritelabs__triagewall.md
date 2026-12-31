# pherritelabs/triagewall

⭐ 15 · Python · AGPL-3.0 · 推送 2026-12-25 · [GitHub](https://github.com/pherritelabs/triagewall) · [官网](https://triagewall.io) · 组织维护

**自托管 SOC 的本地 LLM 告警分流队列**

面向自托管安全运维场景的告警分流工具：读取 Suricata eve.json 与可选的 Wazuh alerts.json，先按本地策略规则消解熟悉噪声，剩余告警交由同主机 Ollama 本地模型推理给出裁决，操作者复核后可预览并显式激活规则变更。全程数据留在自有硬件，不对流量做阻断，仅以只读方式接入传感器，配置写入默认关闭并需 API key。提供引导式安装、Docker Compose 部署与纯浏览器离线演示。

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

- 策略规则优先、本地模型处理残余告警的两级分流机制
- Suricata/Wazuh 只读接入，告警证据与推理不出本地硬件
- SQLite（WAL）记录决策、反馈、配置与审计历史
- 提供版本化 gold-set 评估方法与发布证据

## 适用场景

- 自建 SOC 中筛选 Suricata/Wazuh 告警的优先级
- 在不外传数据的前提下用本地模型辅助研判
- 将高频告警流压缩为需人工调查的调查队列
- 用离线浏览器演示评估分流流程

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L8: Your rules handle familiar noise. A local Ollama model reviews the rest.
> L65: |Triage|Match scoped policy rules first. Send remaining alerts to your local model.|
> L195: |Ollama|Core|Local inference; no cloud-model dependency|

## 星数曲线

```mermaid
xychart-beta
    title "pherritelabs/triagewall 星数(近 2 点)"
    x-axis ["2026-12-16", "2026-12-31"]
    y-axis "stars" 14 --> 16
    line [15, 15]
```

2026-12-16 15 → 2026-12-31 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `d0ae0685aae3` · [字段定义](../../DATASET.md)*
