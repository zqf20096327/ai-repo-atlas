# NickNaso/heimdall

⭐ 3 · Go · Apache-2.0 · 推送 2026-12-08 · [GitHub](https://github.com/NickNaso/heimdall) · [官网](https://github.com/NickNaso/heimdall) · 个人维护

**AI 辅助的 Linux 内核行为观测与入侵告警诊断工具**

由两个进程组成：热路径 heimdall 通过 eBPF（CO-RE，仅 tracepoint，无 kprobes）捕获 exec 与出站 TCP 事件，在纯 Go 管线中做统计基线学习（EWMA/z-score）与新颖性信号打分，输出可解释告警；冷路径 heimdall-explain 通过 JSON 管道接收告警链，用规则、本地 LLM（Ollama）或带只读工具的 agent 后端生成诊断报告，模型慢不会阻塞传感器。需 Linux ≥5.8 与 BTF，源码编译为静态二进制；LLM 诊断为可选后端。项目自述处于早期阶段，接口与输出格式可能变化。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- eBPF CO-RE 传感器，无需内核模块与目标机内核头文件，仅依赖 BTF
- 统计异常检测（EWMA/rate_spike/novel_exec/novel_connect）与进程链标记传播
- 解耦的诊断 worker：offline 规则 / ollama LLM / agent 只读工具三种后端
- 内存有界设计，溢出与丢弃均计数并记录

## 适用场景

- 检测 Linux 主机上的可疑进程链（如 /tmp 新二进制拉起 curl 外连）
- 对安全告警链生成可读的事件诊断报告
- 在无 LLM 环境下仅用规则后端做告警解释

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L6:  eBPF sensors (C, CO-RE) · a zero-allocation Go pipeline · statistical anomaly detection · LLM-powered incident diag
> L41: - **Decoupled AI diagnosis.** A separate, unprivileged worker turns alert chains into
> L62: |Models|deterministic statistics in pure Go|rules, local or remote LLMs|

## 星数曲线

```mermaid
xychart-beta
    title "NickNaso/heimdall 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-12"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-10 3 → 2026-12-12 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `b5c440f6687a` · [字段定义](../../DATASET.md)*
