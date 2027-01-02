# ovg-project/kvcached

⭐ 2,017 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/ovg-project/kvcached) · 组织维护

**共享 GPU 上 LLM 服务的弹性虚拟化 KV cache 库**

面向 LLM serving/training 场景的 KV cache 库，将操作系统式虚拟内存抽象引入 LLM 系统：逻辑 KV 与物理显存解耦，先保留虚拟地址、按需回填物理显存，实现弹性分配与多模型共享 GPU。以插件形式接入 SGLang 与 vLLM，无需修改引擎，支持前缀缓存、内存限额控制、路由与休眠、CPU KV offloading 及 AMD ROCm。提供 kvctl CLI 与生产控制 API、Prometheus 指标。依赖 Python 3.10-3.14 与 PyTorch ≥2.10。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 虚拟内存抽象实现 KV cache 按需分配与回收
- 以插件接入 SGLang/vLLM，引擎无需修改
- kvctl CLI 与版本化 API 做内存预算与水位回收控制
- 支持 NVIDIA/AMD(ROCm) GPU 与 CPU KV offloading

## 适用场景

- 多个 LLM 弹性共享一张 GPU 并发部署
- Serverless 场景下模型按需拉起与释放
- 推理与训练/微调等 GPU 负载混部
- 复合 AI 系统在有限显存上流水线部署多模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L18: kvcached (KV cache daemon) is a KV cache library for LLM serving/training on **shared GPUs**. By bringing OS-style 
> L29: - **Support mainstream serving engines**: integrate with SGLang and vLLM.
> L101: kvcached can be installed as a plugin with existing SGLang or vLLM environment.

## 星数曲线

```mermaid
xychart-beta
    title "ovg-project/kvcached 星数(近 18 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-16", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 1995 --> 2073
    line [2060, 2059, 2061, 2062, 2064, 2067, 2026, 2028, 2001, 2003, 2006, 2008, 2009, 2010, 2013, 2014, 2017, 2017]
```

2026-12-04 2,060 → 2027-01-02 2,017（-43）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `9d3dc3a0c345` · [字段定义](../../DATASET.md)*
