# ovg-project/kvcached

⭐ 2,061 · Python · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/ovg-project/kvcached) · 组织维护

**共享 GPU 上 LLM 服务的弹性 KV cache 虚拟化库**

kvcached 是面向 LLM serving/training 的 KV cache 库，通过 OS 式虚拟内存抽象，将 KV cache 的 GPU 虚拟地址与物理显存分配解耦，实现按需弹性分配与回收。以插件形式集成到现有 SGLang/vLLM 环境，支持内存限额控制、前端路由与空闲休眠、自动前缀缓存与流水线并行，兼容 NVIDIA 与 AMD(ROCm) GPU。提供 PyPI、源码与 Docker 安装方式，配套 benchmark 脚本验证效果。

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

- KV cache 弹性分配：按实际负载动态分配与回收 GPU 显存
- GPU 虚拟内存抽象：逻辑 KV 与物理显存通过运行时映射解耦
- 以插件集成 SGLang 与 vLLM，支持 MHA/GQA/MLA/滑动窗口/混合注意力
- 提供 kvcached CLI 与带版本的生产控制 API 做内存限额

## 适用场景

- 多个 LLM 弹性共享单卡显存并发部署
- 按需启停模型的 serverless LLM 部署
- 推理与训练/微调等 GPU 任务混部
- 流水线中多个专用模型的组合 AI 系统部署

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L18: kvcached (KV cache daemon) is a KV cache library for LLM serving/training on **shared GPUs**. By bringing OS-style 
> L29: - **Support mainstream serving engines**: integrate with SGLang and vLLM.
> L98: kvcached can be installed as a plugin with existing SGLang or vLLM environment.

## 星数曲线

```mermaid
xychart-beta
    title "ovg-project/kvcached 星数(近 18 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-07"]
    y-axis "stars" 1948 --> 2071
    line [1958, 2034, 2038, 2037, 2040, 2041, 2045, 2049, 2050, 2051, 2052, 2054, 2055, 2056, 2058, 2060, 2059, 2061]
```

2026-11-07 1,958 → 2026-12-07 2,061（+103）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `fdae30b11bc8` · [字段定义](../../DATASET.md)*
