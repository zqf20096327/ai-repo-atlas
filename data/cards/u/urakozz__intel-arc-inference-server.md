# urakozz/intel-arc-inference-server

⭐ 46 · C++ · AGPL-3.0 · 推送 2026-12-06 · [GitHub](https://github.com/urakozz/intel-arc-inference-server) · 个人维护

**面向 Intel Arc Pro B70 显卡的从零编写的 LLM 推理服务器**

以手写 Level Zero / OpenCL 内核为各运行模型调优的 LLM 推理服务器，底层不使用 PyTorch 与 vLLM。提供 OpenAI 兼容 API，面向长编码 agent 会话；默认开启投机解码与前缀缓存，支持单卡/双卡 tp、pp、replica 并行，每卡最多 4 个并发请求共享 KV cache。运行需 Linux 主机及 xe 内核驱动；提供 Docker 镜像、tarball 或源码编译三种获取方式，许可证为 AGPL-3.0 并附商业许可。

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

- 手写 Level Zero / OpenCL 内核，底层无 PyTorch / vLLM
- 默认开启投机解码（MTP head / DFlash 2 drafter）与前缀缓存
- OpenAI 兼容 API，支持单卡/双卡 tp、pp、replica 并行与多请求共享 KV cache
- 提供 Docker 镜像、tarball 与源码编译三种安装方式

## 适用场景

- 在 Intel Arc Pro B70 上本地运行 Qwen 系列模型提供推理服务
- 为 opencode 等编码 agent 提供长上下文推理后端
- 在单张 32GB 卡上运行 262,144 token 长上下文模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: **A fast LLM server for one or two Intel Arc Pro B70 cards, written from scratch.** Hand-written Level Zero / OpenCL
> L4: kernels tuned for each model it runs - no PyTorch, no vLLM underneath - and an OpenAI-compatible API built for long
> L111: ```sh

## 星数曲线

```mermaid
xychart-beta
    title "urakozz/intel-arc-inference-server 星数(近 15 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09"]
    y-axis "stars" 8 --> 49
    line [11, 12, 13, 15, 19, 22, 23, 24, 26, 31, 33, 34, 38, 44, 46]
```

2026-11-19 11 → 2026-12-09 46（+35）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `de0fb49ad209` · [字段定义](../../DATASET.md)*
