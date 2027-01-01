# openfabric-systems/simllm

⭐ 54 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/openfabric-systems/simllm) · [官网](https://openfabric-simllm-codex.yifenwan.chatgpt.site) · 组织维护

**在购入硬件前预测大规模 LLM 服务部署性能的网络级模拟器**

SimLLM 将 vLLM/SGLang 的真实前端调度器与模拟 GPU 执行器和包级离散事件网络后端（ATLAHS + htsim）耦合，在虚拟时钟上输出 TTFT、TPOT、goodput 与 SLO 达成率，用于在购买或租用硬件前预测部署性能。支持离线开环与闭环两种耦合模式，vLLM 通过既有 --distributed-executor-backend 标志接入、SGLang 通过插件框架接入，不修改框架代码。构建需要 C++17 工具链与 CMake，支持 Linux（GCC/Clang）与 Windows（MSVC），Python 适配器跨平台调用原生 HTSIM 可执行文件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 接入 vLLM/SGLang 真实调度器，仅替换模型执行为校准计算成本模型
- 包粒度网络模拟（Clos fabric、RNIC 模型、DCQCN/rnic-cn 端点）
- 闭环模式下模拟完成时间反馈进调度器时钟，影响批处理决策
- examples/ 下的研究附带预注册期望与审计后的 RESULTS.md

## 适用场景

- 在采购 GPU 集群前预测目标 LLM 服务的 TTFT/TPOT 与 goodput
- 评估 64+ 节点规模下 incast 与拥塞对服务指标的影响
- 对比不同并行策略下网络耗时占请求时间的比例
- 校准 RNIC/DCQCN 模型并验证端到端闭环

## 场景标签

 · 领域:LLM 基础设施/部署模拟

## 证据(README 行号)

> L20: SimLLM predicts the serving performance (TTFT, TPOT, goodput, SLO
> L30: packet-level network backend (ATLAHS + htsim), so scheduling,
> L49: - **No forks.** vLLM plugs in through its existing

## 星数曲线

```mermaid
xychart-beta
    title "openfabric-systems/simllm 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-07", "2026-12-31", "2027-01-01"]
    y-axis "stars" 51 --> 55
    line [52, 53, 54, 54]
```

2026-12-03 52 → 2027-01-01 54（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `046e753fb4bf` · [字段定义](../../DATASET.md)*
