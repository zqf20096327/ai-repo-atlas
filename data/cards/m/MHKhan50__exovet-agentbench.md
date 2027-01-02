# MHKhan50/exovet-agentbench

⭐ 10 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/MHKhan50/exovet-agentbench) · 个人维护

**面向科研的开普勒候选星代理式证据获取基准**

将开普勒 DR25 补充目录候选判别（CANDIDATE vs FALSE POSITIVE）中的证据查看建模为序贯、成本受限的决策问题：代理从低成本信号指标起步，可请求几何、模型拟合质量、恒星背景等证据组，在置信度阈值或预算耗尽时停止。提供确定性策略与可选本地 Ollama 代理，5,323 个 KOI、按宿主星分组的五折验证，输出指标表与可审计的工具调用轨迹；明确声明不可用于物理确认或分配望远镜时间。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 把证据获取建模为预算约束下的序贯决策基准
- 确定性策略无需语言模型即可运行，本地 Ollama 作为可选对照
- 输出可审计的序贯工具使用轨迹与元数据
- 五折按宿主星分组、含泄漏控制与 bootstrap 区间

## 适用场景

- 研究 LLM 代理在成本受限下的证据请求决策
- 复现论文中的预算扫描实验并核对每个数字
- 作为特征获取/主动特征选择方法的天文领域测试床

## 场景标签

`科研工具` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L8: ExoVet-AgentBench studies whether a tool-using agent can request only the most useful groups of astronomical evidenc
> L10: The agent starts with inexpensive transit signal metrics, then may request transit geometry, model-fit quality or s
> L22: 3. Can a small local LLM choose valid evidence requests under explicit tool and budget constraints?

## 星数曲线

```mermaid
xychart-beta
    title "MHKhan50/exovet-agentbench 星数(近 4 点)"
    x-axis ["2026-12-26", "2026-12-28", "2026-12-31", "2027-01-02"]
    y-axis "stars" 6 --> 11
    line [7, 9, 10, 10]
```

2026-12-26 7 → 2027-01-02 10（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `afc6c071c409` · [字段定义](../../DATASET.md)*
