# devlup-labs/CogniOS

⭐ 33 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/devlup-labs/CogniOS) · 组织维护

**Linux 用户的系统观测守护进程：诊断卡顿、保护前台体验并记录崩溃**

运行于用户空间的 Linux 系统观测与自适应优化平台，无需内核补丁：每秒采集 /proc 与 PSI 遥测写入 SQLite；用 Isolation Forest 按工作负载检测异常；用 XGBoost + 确定性规则分类工作负载并动态调整进程 nice 值，退出时自动回滚；维护 30 分钟滚动 BlackBox 记录用于崩溃取证。自然语言根因分析走 Groq API（Gemini/Ollama 为后备），无 API key 时以确定性规则降级。需 Python 3.11+，仅支持 Linux。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 1 秒级 /proc + PSI 双层遥测采集与 SQLite WAL 存储
- 按工作负载切换的 Isolation Forest 异常检测基线
- 安全门控的 nice 优先级调整与自动状态回滚
- 30 分钟 BlackBox 滚动记录与 Z-score 因果链取证

## 适用场景

- 笔记本变卡时找出占用资源的进程和原因
- 编译/游戏时自动提升前台进程优先级
- 系统崩溃后回放崩溃前 30 分钟的事件链

## 场景标签

 · 领域:操作系统/可观测性

## 证据(README 行号)

> L24: > **CogniOS** is an AI-assisted Linux system observability and adaptive workload optimization platform that operate
> L44: - **Responsive Unified Dashboard (Browser & Native Desktop Shell)**: Cyberpunk dark UI built with **Streamlit** + *
> L121: ```bash

## 星数曲线

```mermaid
xychart-beta
    title "devlup-labs/CogniOS 星数(近 9 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 8 --> 35
    line [10, 11, 15, 16, 19, 20, 26, 32, 33]
```

2026-12-21 10 → 2027-01-01 33（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `560ecc3ac3c2` · [字段定义](../../DATASET.md)*
