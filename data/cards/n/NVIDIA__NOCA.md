# NVIDIA/NOCA

⭐ 15,239 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/NVIDIA/NOCA) · [官网](https://docs.nvidia.com/noca/docs/overview) · 组织维护

**面向研究者的隔离环境 computer-use agent 实验工具包与 CLI**

NOCA 是面向研究计算机使用（computer use）安全性的实验工具包：CLI（Go）创建并管理目标 VM 与 OpenShell 沙箱、路由模型请求并监控任务；Python agent 在沙箱内以 planner/executor/assessor 三角色通过 computer、browser、terminal 工具执行自然语言任务。提供工具审批、动作录制、事件日志检查，支持多 OpenAI 兼容端点与 MCP 工具接入，CLI router 使模型凭据不进入沙箱。OSWorld、WebArena 等基准结果随文档给出，模型权重不捆绑，配 arXiv 论文。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- planner/executor/assessor 三角色架构，规划与执行可用不同端点
- CLI 拉取并验证签名的 ghcr.io/nvidia/noca agent 容器镜像
- 工具审批与输入请求机制，任务动作与结果可录制回放
- 通过 HTTPS VM 服务控制目标机的屏幕、浏览器与终端

## 适用场景

- 在隔离目标机上研究沙箱策略与工具审批对 agent 行为的约束
- 对比不同模型在规划、执行、评估角色下的任务表现
- 检查录制的 agent 轨迹，分析失败案例
- 运行照片调色、订票、CAD 建模等可复现示例任务

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L19: **NOCA** is an experimental toolkit for researchers studying secure computer use by AI agents across desktop applic
> L64: 1. You or your automation run CLI commands. The CLI provisions a target VM (Multipass, or your own machine over SSH
> L66: 3. The agent in the sandbox calls the VM's services over HTTPS and asks the model endpoint you configured what to d

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA/NOCA 星数(近 12 点)"
    x-axis ["2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 0 --> 16697
    line [651, 2113, 6169, 8348, 10937, 12154, 12938, 13299, 13608, 14943, 15239, 15239]
```

2026-12-20 651 → 2027-01-02 15,239（+14,588）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `bcc8ecab2ff2` · [字段定义](../../DATASET.md)*
