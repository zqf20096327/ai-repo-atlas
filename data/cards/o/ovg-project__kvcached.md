# ovg-project/kvcached

⭐ 2,026 · Python · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/ovg-project/kvcached) · 组织维护

**让多个 LLM 在共享 GPU 上弹性分配 KV cache 的库**

面向 LLM 推理/训练场景的 KV cache 库，把操作系统式虚拟内存抽象引入 GPU 显存管理：KV cache 先保留虚拟地址，使用时再映射物理显存，实现按需分配与动态回收。作为插件接入现有 SGLang/vLLM 环境，提供 CLI 与生产控制 API 做内存限额、前端路由与空闲休眠，支持前缀缓存与流水线并行，覆盖 NVIDIA 与 AMD ROCm。安装方式含 PyPI、源码与引擎镜像 Docker。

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

- KV cache 虚拟化：逻辑地址与物理显存解耦，按需分配回收
- 以插件形式接入 SGLang 与 vLLM，无需改引擎
- 内存限额 CLI 与 revisioned 生产控制 API、路由与休眠模式
- 支持 AMD ROCm 与 NVIDIA，自动前缀缓存（APC/RadixCache）

## 适用场景

- 在同一块 GPU 上并发部署多个 LLM 而不做静态显存划分
- 间歇性负载下降低 TTFT 并减少 GPU 采购量
- 检索/推理/摘要等多模型流水线在小显存机器上部署
- 推理服务与训练/微调任务共存于同一 GPU

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L18: kvcached (KV cache daemon) is a KV cache library for LLM serving/training on **shared GPUs**. By bringing OS-style 
> L29: - **Support mainstream serving engines**: integrate with SGLang and vLLM.
> L99: kvcached can be installed as a plugin with existing SGLang or vLLM environment.

## 星数曲线

```mermaid
xychart-beta
    title "ovg-project/kvcached 星数(近 16 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-16", "2026-12-17"]
    y-axis "stars" 2022 --> 2071
    line [2049, 2050, 2051, 2052, 2054, 2055, 2056, 2058, 2060, 2059, 2061, 2062, 2064, 2067, 2026, 2026]
```

2026-11-18 2,049 → 2026-12-17 2,026（-23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `f47b2be883c1` · [字段定义](../../DATASET.md)*
