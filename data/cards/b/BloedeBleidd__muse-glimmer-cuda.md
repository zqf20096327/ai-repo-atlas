# BloedeBleidd/muse-glimmer-cuda

⭐ 5 · C++ · NOASSERTION · 推送 2026-12-29 · [GitHub](https://github.com/BloedeBleidd/muse-glimmer-cuda) · 个人维护

**面向 16GB Blackwell GPU 的 30B 多模态模型裸机 CUDA 推理服务器**

为 Meta Muse Glimmer 1.5 30B 构建的 C++20/CUDA（sm_120a）推理服务器，不封装 PyTorch/cuBLAS/ggml，所有内存池与热点 CUDA 内核直接手写，仅动态链接 libcudart.so.13 与 libpcre2-8。提供 4.00bpw EXL3 权重、DFlash-2 无损推测解码（295–517 tok/s）、512K 混合上下文（128K 驻留 VRAM + PCIe Gen5 流式扩展）、零 VRAM 占用的 GPU 视觉编码与 VRAM→DDR5→NVMe 三级多会话前缀缓存。支持 OpenAI 兼容 API（SSE 流式、tool_calls）。针对单张 RTX 5070 Ti 16 GB 专配，硬件要求被明确定义。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 裸机 C++20/CUDA（sm_120a）实现，仅链接 libcudart.so.13 与 libpcre2-8
- DFlash-2 树形推测解码，与单 token 解码 100% 位对齐无损
- 512K 混合 KV 缓存：128K 驻留 GDDR7 + PCIe Gen5 分层流式传输
- 零 VRAM 持久占用的 6-bpw GPU 视觉编码与 VRAM→DDR5→SSD 三级会话缓存

## 适用场景

- 在单张 16GB 消费级 Blackwell GPU 上运行 30B 多模态模型
- agentic 工作流中多个编码/研究会话的热切换与恢复
- 长上下文（数十万 token）代码库或文档的推理服务
- 需要图像/截图理解的多模态推理请求

## 场景标签

`多模态` `推理引擎` · 领域:感知与多模态

## 证据(README 行号)

> L3: A bare-metal C++20/CUDA (`sm_120a`) inference server built specifically for **Meta Muse Glimmer 1.5 30B** on a singl
> L7: Rather than wrapping PyTorch, `cuBLAS`/`cuBLASLt`, or `ggml`, every memory pool and hot CUDA kernel is written direc
> L84: ## Quick Start & API

## 星数曲线

```mermaid
xychart-beta
    title "BloedeBleidd/muse-glimmer-cuda 星数(近 3 点)"
    x-axis ["2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 3 --> 6
    line [4, 5, 5]
```

2026-12-30 4 → 2027-01-02 5（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `0270c5f16628` · [字段定义](../../DATASET.md)*
