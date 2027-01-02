# openfabric-systems/simllm

⭐ 54 · Python · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/openfabric-systems/simllm) · [官网](https://openfabric-simllm-codex.yifenwan.chatgpt.site) · 组织维护

**为 LLM 推理部署提供包级网络仿真，购硬件前预测 TTFT/TPOT**

SimLLM 将真实推理框架的前端调度器（vLLM/SGLang）与模拟的 GPU 执行器及包级离散事件网络仿真器（ATLAHS + htsim）耦合，在虚拟时钟上输出 TTFT、TPOT、goodput 与 SLO 达标率。工作负载模型生成请求，调度器步的集合通信流量经 RNIC 模型在 Clos 拓扑上传输，仿真完成时间可回写调度器时钟（闭环模式）。vLLM 通过现有 --distributed-executor-backend 参数接入，SGLang 经插件框架接入，无需 fork。HTSIM 需用 C++17 工具链自行构建，Python 适配器无需 Windows 专用版本。由 OpenFabric 发起，ETH Zurich、CSCS、Stanford 等机构支持。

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

- 复用 vLLM/SGLang 未修改的真实调度器，仅替换模型执行为校准的代价模型
- 包粒度网络仿真：incast、队列积压、拥塞控制振荡等对 TTFT/TPOT 的影响
- 支持开环（离线 trace）与闭环（仿真时间反馈调度器）两种耦合模式
- GPU/NIC 统一为端口设备模型，支持 PCIe、NVLink、xGMI、UALink 端口声明

## 适用场景

- 在采购或租用 GPU 集群前预测大模型服务部署的性能
- 评估 64+ 节点规模下网络拥塞对 SLO 达成的影响
- 对比预填充/解码分离部署的 KV 传递拓扑配置

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L20: SimLLM predicts the serving performance (TTFT, TPOT, goodput, SLO
> L44: - **Frontends are real, GPUs are simulated.** The framework's own
> L49: - **No forks.** vLLM plugs in through its existing

## 星数曲线

```mermaid
xychart-beta
    title "openfabric-systems/simllm 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-07", "2026-12-31", "2027-01-02"]
    y-axis "stars" 51 --> 55
    line [52, 53, 54, 54]
```

2026-12-04 52 → 2027-01-02 54（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `9cfc3fd4150d` · [字段定义](../../DATASET.md)*
