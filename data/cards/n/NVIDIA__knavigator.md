# NVIDIA/knavigator

⭐ 93 · Go · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/NVIDIA/knavigator) · 组织维护

**面向开发者的 Kubernetes 上 AI/ML 调度系统测试与优化工具包**

Knavigator 通过 Kubernetes API 与集群交互，对 AI/ML 工作负载的调度系统进行分析、测试、基准评测与优化，覆盖故障排查、混沌工程、性能分析等需求。借助 KWOK 创建虚拟节点，可在无需真实工作负载的情况下开展大规模实验；运行结果记录 pod 时间线、等待时间、GPU 利用率与碎片化、按作业规模与账户的公平性等指标，写入 results.json 并可选推送至 Pushgateway。支持命令行执行 workflow 文件、HTTP 服务接收 workflow 或作为 Go 包嵌入，任务顺序执行、任一失败即整体判定失败。从源码用 Go 构建，另提供容器镜像与 Helm charts。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 利用 KWOK 虚拟节点支持大规模实验而无需真实工作负载
- 记录调度结果指标：pod 时间线、GPU 利用率与碎片化、公平性
- 三种运行方式：CLI workflow、HTTP 服务器、Go 包
- 提供 scheduler conformance 测试与 SubmitTrace 作业轨迹回放

## 适用场景

- 对 Kubernetes 上 AI/ML 批处理调度器做基准评测与对比
- 用虚拟节点低成本开展大规模调度混沌工程实验
- 回放种子/CSV 作业轨迹测试调度系统表现
- 验证各调度器支持哪些工作负载

## 场景标签

 · 领域:AI/ML 基础设施/调度测试工具

## 证据(README 行号)

> L10: Knavigator is a project designed to analyze, optimize, and compare scheduling systems, with a focus on AI/ML worklo
> L20: With `-results <dir>`, Knavigator also records how a run went: pod timelines, wait times, GPU utilization and fragm

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA/knavigator 星数(近 7 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-11-30", "2026-12-05", "2026-12-10", "2026-12-22", "2026-12-23"]
    y-axis "stars" 86 --> 94
    line [87, 88, 90, 91, 92, 93, 93]
```

2026-11-24 87 → 2026-12-23 93（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `d5bf508117e1` · [字段定义](../../DATASET.md)*
