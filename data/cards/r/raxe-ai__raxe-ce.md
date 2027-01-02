# raxe-ai/raxe-ce

⭐ 121 · Python · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/raxe-ai/raxe-ce) · [官网](https://raxe.ai) · 组织维护

**本地运行的 LLM 提示与 AI Agent 威胁扫描器**

以 Python 包形式发布的提示注入/越狱/工具攻击扫描器，在用户本机运行：L1 层为随包内置的 515+ 条规则（14 个威胁家族，P95 <5ms），L2 层为 5 头神经网络集成检测（约 40ms），可检测提示注入、编码攻击及 Agent 场景的目标劫持、记忆投毒、工具链滥用等。提供 LangChain/LiteLLM 等框架回调集成、后台异步扫描模式，可配置仅记录或阻断威胁，并支持向 Splunk 等 SIEM 输出检测事件。需 Python 3.10+，匿名遥测在免费版中默认开启。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 双层检测：515+ 规则（<5ms）+ 5 头神经网络集成（~45ms 合计）
- 100% 本地运行，提示不离开设备
- Agent 专项扫描：目标劫持、记忆投毒、工具链校验、多 Agent 交接
- LangChain/LiteLLM 集成与 Splunk/Sentinel 等 SIEM 输出

## 适用场景

- 上线 AI Agent 前拦截提示注入与越狱攻击
- 满足数据驻留要求的安全团队本机扫描提示内容
- 将 Agent 威胁检测事件接入 SOC/SIEM 流程
- 对多 Agent 通信与工具调用序列做安全校验

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L34: - **515+ detection rules** covering prompt injection, jailbreaks, encoding attacks
> L35: - **On-device ML ensemble** (5 neural network heads) for novel attacks
> L49: L1 rule scans complete in under 5ms. L2 ML detection is included for deeper analysis (~45ms combined).

## 星数曲线

```mermaid
xychart-beta
    title "raxe-ai/raxe-ce 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 120 --> 122
    line [121, 121]
```

2026-12-04 121 → 2027-01-02 121（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `96284d358b4c` · [字段定义](../../DATASET.md)*
