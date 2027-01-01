# hamb1y/nimblechonk

⭐ 88 · C++ · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/hamb1y/nimblechonk) · 个人维护

**面向 Blackwell GPU 的 Linux 原生 MXFP4 MoE 推理引擎与 OpenAI 兼容服务器**

C++20/CUDA/AVX-512/io_uring 编写的本地推理引擎，目标是让 95B-A7B 的 Mistral 5 Nano 以全原生 MXFP4 精度运行在单张 16 GB 消费级 GPU 与 30–32 GB 内存上，提供 OpenAI 兼容 API、SvelteKit 控制台与 JSON 遥测接口。关键机制包括 radix+NVMe 会话缓存、CPU 端 Pixtral 视觉（零 VRAM 占用）与 CPU/RAM/VRAM 守护阈值。仅针对 NVIDIA Blackwell 测试维护，需从源码编译安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 兼容服务器 + 内置 SvelteKit 5 控制台与 SSE 遥测
- radix + NVMe 缓存（radix-turn-rewind、O_DIRECT 会话恢复）
- AVX-512 BF16 在 CPU 上运行 Pixtral ViT，不占 GPU VRAM
- CPU/RAM/NVML VRAM 硬软双守护阈值

## 适用场景

- 在 16 GB 显卡上本地跑 Mistral 5 Nano 并接入编码 agent
- 为 agent 长上下文场景减少重复 prefill 停顿
- 本地多模态聊天（拖拽图片）且不挤占显存

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L15: **NimbleChonk** (`v1.2.1`) is a native Linux **C++20 / CUDA / AVX-512 / `io_uring`** inference engine and OpenAI-co
> L30: Start the server (`nimblechonk serve`) and open `http://127.0.0.1:4001/` for the built-in SvelteKit 5 console (Tele

## 星数曲线

```mermaid
xychart-beta
    title "hamb1y/nimblechonk 星数(近 3 点)"
    x-axis ["2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 0 --> 96
    line [4, 53, 88]
```

2026-12-30 4 → 2027-01-01 88（+84）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `f19037eee14f` · [字段定义](../../DATASET.md)*
