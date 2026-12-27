# devlup-labs/CogniOS

⭐ 19 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/devlup-labs/CogniOS) · 组织维护

**面向 Linux 用户的 AI 辅助系统可观测与自适应调度守护程序**

运行于用户空间的 Linux 系统可观测与优化平台：每秒采集 /proc 与 PSI 遥测数据，通过 Isolation Forest 按工作负载检测异常，用 XGBoost 加规则引擎分类活跃工作负载并动态调整进程 nice 优先级（带回滚机制），维护 30 分钟循环 SQLite 缓冲作为崩溃取证记录器，可通过 Groq/ Gemini/本地 Ollama 生成自然语言根因分析（无 LLM 时提供确定性回退）。提供桌面与浏览器双形态仪表盘，一键安装脚本部署 systemd 守护服务。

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

- 每秒采集 /proc + PSI 双层遥测并存入 SQLite WAL 数据库
- 按工作负载切换的 Isolation Forest 异常检测与 XGBoost 分类
- 安全门控的 nice 优先级调整与崩溃时自动回滚
- 30 分钟 BlackBox 飞行记录器与崩溃取证链

## 适用场景

- 诊断笔记本电脑卡顿的原因
- 崩溃或死机后回溯 30 分钟内的系统事件
- 编译或游戏时自动提升前台进程优先级
- 用自然语言查询系统异常根因

## 场景标签

 · 领域:系统运维/可观测性

## 证据(README 行号)

> L24: > **CogniOS** is an AI-assisted Linux system observability and adaptive workload optimization platform that operate
> L111: |**AI Explainability & Synthesis**|Groq Cloud API (model set by `GROQ_MODEL`) with Gemini / Ollama fallback and a 

## 星数曲线

```mermaid
xychart-beta
    title "devlup-labs/CogniOS 星数(近 5 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 9 --> 20
    line [10, 11, 15, 16, 19]
```

2026-12-21 10 → 2026-12-27 19（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `e0ee20c1cc9f` · [字段定义](../../DATASET.md)*
