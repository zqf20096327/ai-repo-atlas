# hrygo/inferbench

⭐ 15 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/hrygo/inferbench) · 组织维护 · 中文 README

**分布式大模型推理压测编排与离线分析工具链**

将控制面、节点代理、四引擎发压、自动拓扑发现、实时监控与离线分析集成在同一 Python 安装包中，提供 6 视图 Web 控制台、CLI 与 10 个 Agent 技能（51 个工具接口）三类入口。面向需要在多节点、多框架环境下复现压测、定位瓶颈并支持内网断网部署的工程团队，提供两阶段人工确认、独占租约、显存熔断、脱敏导出与不可篡改记录等安全机制，并支持 x86_64/aarch64 离线自解压安装与升级回滚。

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

- Web/CLI/Agent 三入口，10 个 Agent 技能（51 个工具接口）
- 自动识别 SGLang/vLLM/MindIE 并行策略与 PD 角色
- 离线自解压安装支持 x86_64/aarch64，升级失败 60s 自动回滚
- 压测须人工确认+独占租约，显存 95% 自动熔断

## 适用场景

- 内网断网环境下对大模型推理服务做标准化压测
- 多节点多框架下复现实验并定位推理瓶颈
- 需要脱敏与不可篡改记录的合规压测交付

## 场景标签

 · 领域:LLM 基础设施/推理压测

## 证据(README 行号)

> L1: InferBench — Agent-First Distributed LLM Inference Benchmarking Platform
> L3: **面向分布式大模型推理的自动化压测编排 · 拓扑观测 · 离线分析平台**
> L21: |**交互与自动化**|手工命令与界面两套口径|**6 视图 Web 界面 + 10 个 Agent 技能（51 个工具接口）** 同步支持|

## 星数曲线

```mermaid
xychart-beta
    title "hrygo/inferbench 星数(近 3 点)"
    x-axis ["2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 11 --> 16
    line [12, 15, 15]
```

2026-12-23 12 → 2026-12-25 15（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `ff6ddec93f7e` · [字段定义](../../DATASET.md)*
