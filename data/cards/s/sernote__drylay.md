# sernote/drylay

⭐ 30 · JavaScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/sernote/drylay) · [官网](https://drylay.tech/) · 个人维护

**LLM 平台容量规划模拟器：上线前在同一 JSON 上试算变更**

Drylay 用一个 JSON 描述 AI 平台（网关、路由、前缀缓存、LLM 副本池、外部 API、多步 agent），以离散事件模拟引擎在浏览器棋盘、CLI 与 agent skill 三处运行同一确定性引擎，输出 TTFT、成功率、缓存命中与成本等指标。支持相同种子下的 A/B 对比、容量搜索（--find nodes）、SLO 断言与 CI 集成；场景默认标记 assumed，需用 GuideLLM 基准校准节点速度并用 Prometheus 的 vLLM 指标回测后方可标为 calibrated/validated。运行于 Node.js 或浏览器，无需 Python 或 GPU。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 浏览器棋盘、CLI 与 agent skill 共用同一确定性引擎，同种子结果一致
- 相同流量下的 A/B 对比与多种子一致性检验
- 容量搜索命令按 SLO 求最小节点数
- 提供 skill install 将编辑-验证流程接入 Claude Code/Codex/Cursor

## 适用场景

- 上线前试算网关/缓存/路由改动对延迟和成本的影响
- 估算流量增长后需要多少个 LLM 副本节点
- 在 PR 中附带平台变更的量化对比报告
- 把平台调优任务交给编码 agent 自动跑 review

## 场景标签

`MLOps` · 领域:训练与推理

## 证据(README 行号)

> L7: One JSON file describes the platform. Edit it on the browser board or with a coding agent, then run the same engine 
> L21: - **One engine everywhere.** The browser simulator, the `drylay` CLI and the agent skill run the same deterministic
> L124: Where the LLM node numbers come from: `calibrate` fits `prefillTps` and `decodeTps` from a GuideLLM benchmark of y

## 星数曲线

```mermaid
xychart-beta
    title "sernote/drylay 星数(近 10 点)"
    x-axis ["2026-12-04", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-30", "2027-01-02"]
    y-axis "stars" 4 --> 32
    line [6, 17, 24, 25, 26, 27, 28, 29, 30, 30]
```

2026-12-04 6 → 2027-01-02 30（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `38d8fba876fa` · [字段定义](../../DATASET.md)*
