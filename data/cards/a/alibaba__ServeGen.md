# alibaba/ServeGen

⭐ 203 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/alibaba/ServeGen) · 组织维护 · 中文 README

**面向 LLM 服务系统的真实负载生成框架**

ServeGen 基于 Alibaba Cloud Model Studio（百炼）对 12 个生产模型数十亿次推理请求的分析，生成贴近真实分布的 LLM serving 负载：覆盖突发到达、随天/周变化的输入输出长度分布、多模态负载的异构数据组成、推理负载的双峰长度分布。以 Python 包形式安装，附带示例脚本与请求分布数据集、脱敏多轮对话及离线批推理 trace。面向研究和部署 LLM 服务系统的开发者与科研人员。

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

- 基于百炼 12 个生产模型、数十亿次推理请求的数据分析
- 支持突发到达、时变长度分布、多模态与推理负载建模
- 附带脱敏多轮对话数据集与离线推理 trace
- 支持 seed 参数复现采样结果

## 适用场景

- 为 LLM 推理服务系统做负载测试与容量评估
- 复现生产级请求到达模式做 serving 研究实验
- 基于发布的多轮对话与离线 trace 做 workload 分析

## 场景标签

 · 领域:LLM 基础设施/系统研究

## 证据(README 行号)

> L3: ServeGen is a framework for generating realistic large language model (LLM) serving workloads.
> L4: Powered by the analysis of billions of inference requests across 12 production models on Alibaba Cloud Model Studio 
> L11: We hope ServeGen can become a data-driven bridge between frontier research and production realities when designing 

## 星数曲线

```mermaid
xychart-beta
    title "alibaba/ServeGen 星数(近 8 点)"
    x-axis ["2026-12-02", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-26", "2026-12-31"]
    y-axis "stars" 196 --> 204
    line [197, 198, 199, 200, 201, 202, 203, 203]
```

2026-12-02 197 → 2026-12-31 203（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `c7730675feb5` · [字段定义](../../DATASET.md)*
