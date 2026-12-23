# BaaRai/ARTEX

⭐ 49,670 · Go · AGPL-3.0 · 推送 2026-12-22 · [GitHub](https://github.com/BaaRai/ARTEX) · 个人维护

**自托管多 agent 渗透测试平台：规划-执行闭环且发现附带证据**

以 Go 单二进制嵌入 Next.js UI、依赖 PostgreSQL 的自托管平台：planner 将目标拆解为 intent，worker 调用真实工具执行并回写资产图与探索图两张关联图，每个发现可绑定捕获的 HTTP 请求/响应证据。自主行为经过 scope 规则、审批门、token/turn 预算与 MITM 录制代理约束。模型无关，可接 Anthropic/OpenAI 兼容端点或本地 Ollama，支持多 provider worker 轮换与故障转移。Docker 三命令部署，也提供脚本、二进制与源码安装路径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 双图架构：资产图记录目标已知信息，探索图记录任务进展与推理链
- MITM 录制代理与浏览器扩展将发现绑定到具体请求/响应证据
- 多 LLM worker 轮换、按 provider 并发与故障转移
- human-in-the-loop 审批、argv-prefix 与 scope/deny 门控

## 适用场景

- 对授权目标执行自动化渗透测试并留存证据链
- 在授权范围内复现多步攻击链（如注入→凭据→横向移动）
- 团队共享资产图并跟踪资产测试覆盖度

## 场景标签

`多智能体` `网络安全` · 领域:Agent 开发

## 证据(README 行号)

> L7: Self-hosted multi-agent offensive security. A planner explores, workers run real tools,
> L21: ARTEX is a self-hosted, LLM-driven penetration testing platform. It is not a chat wrapper around
> L33: - **Autonomy with brakes.** Human-in-the-loop approvals, argv-prefix rules, scope/deny gates,

## 星数曲线

```mermaid
xychart-beta
    title "BaaRai/ARTEX 星数(近 27 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 12724 --> 53028
    line [16082, 17763, 20672, 22190, 23469, 24536, 25654, 27159, 29252, 30746, 32172, 32803, 33389, 34253, 35814, 37080, 38323, 39462, 40541, 42175, 43177, 44888, 45957, 46657, 47461, 48676, 49670]
```

2026-11-24 16,082 → 2026-12-23 49,670（+33,588）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `88a7e89edb57` · [字段定义](../../DATASET.md)*
