# openfabric-systems/simllm

⭐ 54 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/openfabric-systems/simllm) · [官网](https://openfabric-simllm-codex.yifenwan.chatgpt.site) · 组织维护

**为 LLM 部署提供包级网络仿真，购硬件前预测服务性能**

SimLLM 将真实推理框架的前端调度器（vLLM/SGLang，不改动）与模拟的 GPU 执行器和包级离散事件网络仿真器（ATLAHS + htsim）耦合，在虚拟时钟上输出 TTFT、TPOT、goodput 与 SLO 达成率，用于在采购或预留硬件前预测大规模 LLM 服务部署性能。支持开环（离线记录 trace）与闭环（仿真完成时间回写调度器时钟）两种耦合模式。GPU/NIC 统一建模为带端口的设备，覆盖 PCIe/NVLink/Ethernet；需要 C++17 工具链构建 HTSIM 后端。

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

- 真实 vLLM/SGLang 调度器通过既有接口接入，无需 fork
- 包粒度网络仿真（Clos fabric、RNIC 模型、incast/拥塞控制）
- 开环与闭环两种耦合模式，仿真时间回馈调度器
- 支持 disaggregated prefill/decode 会话（最高 56 引擎/448 worker）

## 适用场景

- 采购或预留 GPU 集群前预测 LLM 服务的 TTFT/TPOT/goodput
- 评估 64+ 节点规模下网络拥塞对服务 SLO 的影响
- 对预填充-解码分离部署的 KV 交接拓扑做参数实验

## 场景标签

 · 领域:LLM 基础设施/性能仿真

## 证据(README 行号)

> L20: SimLLM predicts the serving performance (TTFT, TPOT, goodput, SLO
> L28: captures. SimLLM couples the **real frontend scheduler** of your serving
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
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `b5a737fea570` · [字段定义](../../DATASET.md)*
