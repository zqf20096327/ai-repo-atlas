# devlup-labs/CogniOS

⭐ 36 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/devlup-labs/CogniOS) · 组织维护

**Linux 用户的 AI 辅助系统观测守护进程：诊断卡顿并记录崩溃**

运行于用户空间的 Linux 观测守护进程：每秒采集 /proc 与 PSI 遥测存入 SQLite WAL 数据库；用确定性规则引擎加 XGBoost 分类七类工作负载（如 COMPILATION、GAMING），在 CPU 争用时调整进程 nice 值并支持自动回滚；OS Doctor 按工作负载切换 Isolation Forest 模型检测异常并给出根因；BlackBox 维护 30 分钟环形缓冲用于崩溃取证。LLM（Groq，Gemini 备选）仅用于自然语言根因合成，无 API key 时以确定性规则回退，核心功能仍可用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 1 秒级 /proc + PSI 双层遥测采集，SQLite WAL 存储
- XGBoost + 确定性规则引擎的工作负载分类与 nice 优先级调整、崩溃安全回滚
- 按工作负载切换的 Isolation Forest 异常检测模型
- 30 分钟环形 BlackBox 记录器与 Z-score 因果链取证

## 适用场景

- 排查笔记本突然变慢的原因
- 编译时自动提升前台进程优先级、结束后自动还原
- 系统崩溃后回看 30 分钟内的事件时间线定位原因
- 以自然语言询问异常根因与修复建议

## 场景标签

 · 领域:系统运维/可观测性

## 证据(README 行号)

> L24: > **CogniOS** is an AI-assisted Linux system observability and adaptive workload optimization platform that operate
> L41: - **OS Doctor (Workload-Aware Anomaly Detection & AI Triage)**: Per-workload **Isolation Forest** baselines (`brows
> L164: Everything works without a key: OS Doctor then explains anomalies from the measured values, and only the BlackBox 

## 星数曲线

```mermaid
xychart-beta
    title "devlup-labs/CogniOS 星数(近 10 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 8 --> 35
    line [10, 11, 15, 16, 19, 20, 26, 32, 33, 33]
```

2026-12-21 10 → 2027-01-02 33（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `d0fe6c2dfc85` · [字段定义](../../DATASET.md)*
