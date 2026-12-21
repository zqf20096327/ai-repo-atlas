# urakozz/intel-arc-inference-server

⭐ 67 · C++ · AGPL-3.0 · 推送 2026-12-20 · [GitHub](https://github.com/urakozz/intel-arc-inference-server) · 个人维护

**面向 Intel Arc Pro B70 的从零编写 LLM 推理服务器**

从零编写的 LLM 推理服务器，手写 Level Zero 内核，不依赖 PyTorch 或 vLLM，在 Intel Arc Pro B70（Battlemage）卡上提供 OpenAI 兼容 API，面向长 coding-agent 会话场景。自带 Qwen4/Qwen3.8/Inkling 2 Mini/d1 系列的 int4 量化模型与 MTP/DFlash 2/DSpine 投机解码器，支持双卡 tp/replica、int8 KV cache、最多 8 并发请求，可在运行中切换 drafter。运行需 Linux + xe 内核驱动与 GuC 固件 70.83.0+；提供 Docker 镜像、tar 包（另需 Intel 图形 PPA 组件与 glibc 2.43+）和源码构建三种方式；AGPL-3.0 许可并附商业许可选项。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 手写 Level Zero 内核，无 PyTorch/vLLM 底层
- OpenAI 兼容 API，--max-num-seqs 统一配置并发
- 自带 int4 量化与 DFlash 2/DSpine/MTP 投机解码
- 双卡 tp/replica，int8 KV cache，最长 1M 上下文

## 适用场景

- 在 B70 卡上部署编程 agent 后端推理服务
- 本地长上下文（262k–1M）文本/代码处理
- 多 agent 并发共享 GPU 推理资源

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: **A fast LLM server for Intel Arc Pro B70 cards, written from scratch.**
> L5: Hand-written Level Zero kernels for every model it runs, no PyTorch or vLLM underneath, and an OpenAI-compatible
> L109: You need Linux with the `xe` kernel driver. Two cards also need peer-to-peer between them (native from kernel 7.4)

## 星数曲线

```mermaid
xychart-beta
    title "urakozz/intel-arc-inference-server 星数(近 23 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 8 --> 72
    line [13, 15, 19, 22, 23, 24, 26, 31, 33, 34, 38, 44, 46, 49, 51, 53, 55, 57, 59, 62, 64, 65, 67]
```

2026-11-22 13 → 2026-12-21 67（+54）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `fae9b0014b2d` · [字段定义](../../DATASET.md)*
