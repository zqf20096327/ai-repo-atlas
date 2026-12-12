# ovg-project/kvcached

⭐ 2,064 · Python · Apache-2.0 · 推送 2026-12-12 · [GitHub](https://github.com/ovg-project/kvcached) · 组织维护

**面向 LLM 推理引擎的弹性 KV cache 共享库，提升 GPU 利用率**

kvcached 是一个在共享 GPU 上为 LLM 推理/训练提供 KV cache 管理的库：通过 OS 式虚拟内存抽象，将 KV cache 的 GPU 虚拟地址与物理内存分配解耦，实现按需分配与弹性回收，并支持内存限额控制、前端路由与空闲休眠、自动前缀缓存。它以插件形式接入 SGLang 与 vLLM，不改引擎代码，支持流水线并行与 AMD ROCm。安装方式包括 PyPI、源码与官方 Docker 镜像；依赖 Python 3.10–3.14、PyTorch 与 SGLang 或 vLLM 环境。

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

- 通过虚拟内存抽象实现 KV cache 弹性分配与回收
- 以插件方式集成 SGLang 与 vLLM（无需修改引擎）
- 提供 kvcached CLI 与版本化生产控制 API 进行内存限额
- 支持自动前缀缓存（vLLM APC / SGLang RadixCache）与 AMD ROCm

## 适用场景

- 多个 LLM 在同一块 GPU 上弹性共享显存、并发部署
- 按需拉起与释放模型的 serverless LLM 部署
- 推理与训练/微调等 GPU 工作负载共存
- 有限硬件上组合式 AI 流水线的多模型内存调度

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L18: kvcached (KV cache daemon) is a KV cache library for LLM serving/training on **shared GPUs**. By bringing OS-style 
> L29: - **Support mainstream serving engines**: integrate with SGLang and vLLM.
> L98: kvcached can be installed as a plugin with existing SGLang or vLLM environment.

## 星数曲线

```mermaid
xychart-beta
    title "ovg-project/kvcached 星数(近 17 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 2038 --> 2066
    line [2040, 2041, 2045, 2049, 2050, 2051, 2052, 2054, 2055, 2056, 2058, 2060, 2059, 2061, 2062, 2064, 2064]
```

2026-11-13 2,040 → 2026-12-12 2,064（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `5b691cef12fb` · [字段定义](../../DATASET.md)*
