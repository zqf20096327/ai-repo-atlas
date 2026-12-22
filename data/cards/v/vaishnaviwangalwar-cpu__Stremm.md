# vaishnaviwangalwar-cpu/Stremm

⭐ 3 · Python · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/vaishnaviwangalwar-cpu/Stremm) · 个人维护

**漂移数据流上的 ML 模型门控更新与无中断换模工具**

一个 Python 库与 HTTP 服务，解决部署后的 ML 模型在概念漂移下失效的问题：通过多信号漂移门（ADWIN 特征漂移、CUSUM 超额损失、预测不确定度、微簇新颖度）触发更新，影子进程隔离训练候选模型，配对统计检验验证后原子切换，切换后监控并自动回滚。所有模型快照与审计记录存于只追加 SQLite 注册表。当前为研究原型（v0.3.0），仅在合成数据流上评估，未做生产加固。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 多信号漂移门控（ADWIN/CUSUM/不确定度/微簇新颖度）触发模型更新
- 影子进程隔离训练 + 配对统计检验后原子切换，不中断在线预测
- 只追加 SQLite 注册表与 SHA-256 校验的模型快照审计
- HTTP API 提供冻结/回滚/人工审批等运维控制端点

## 适用场景

- 数据流持续到达、需要检测概念漂移并更新模型的在线预测服务
- 模型更新前需要统计验证与审计留痕的 MLOps 流程
- 研究概念漂移检测与安全模型替换机制的实验平台

## 场景标签

`推理引擎` `MLOps` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L9: Stremm separates **serving** from **learning**:
> L12: 2. **Watch for drift** using a multi-signal gate (feature drift via ADWIN, sustained champion excess-loss CUSUM, pr
> L100: |`adapter.py` & `wrappers/`|`ModelAdapter` contract (`predict`, `clone`, `loss`, `update`/`fit`, optional `uncerta

## 星数曲线

```mermaid
xychart-beta
    title "vaishnaviwangalwar-cpu/Stremm 星数(近 2 点)"
    x-axis ["2026-12-14", "2026-12-22"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-14 3 → 2026-12-22 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `a8f6b8aca3bb` · [字段定义](../../DATASET.md)*
