# TechGuardCoders/inkling2-mini-mac-recipe

⭐ 3 · Python · Apache-2.0 · 推送 2026-11-24 · [GitHub](https://github.com/TechGuardCoders/inkling2-mini-mac-recipe) · [官网](https://techguardcoders.github.io/nuemac/) · 组织维护

**在 16 GB M4 Mac 本地运行 Inkling 2 Mini 的一键安装配方**

通过一条 install.sh 命令在 16 GB Apple Silicon Mac 上部署本地 OpenAI 兼容服务器，运行 Thinking Machines 的 Inkling 2 Mini（MLX 或 llama.cpp 构建），附实测基准数据。安装器执行环境检查、按 SHA-256 校验下载模型权重、以登录项形式启动 loopback 服务器，并提供 mini-llm CLI 管理状态、基准与模型切换。README 顶部声明该项目已并入 Nuemac，本仓库保留原配方与 llama.cpp 对比构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一条命令安装，输出本地 OpenAI 兼容 API（127.0.0.1:8080），支持流式、tool calls、4 并发与会话缓存
- MLX 构建通过滑动窗口缓存、8-bit KV cache 与 split-K Metal 内核在 16 GB 内存容纳 96K 上下文
- 安装器做环境检查、pinned revision 下载、SHA-256 校验与 12 题质量自检
- 内置 mini-llm bench 基准工具与三种可切换模型构建

## 适用场景

- 在入门款 M4 Mac 上本地跑长上下文小模型
- 对比 MLX 与 llama.cpp 构建在本机上的推理速度
- 搭建仅监听本机的 OpenAI 兼容推理端点

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L20: context** on a **base M4 Mac mini with 16 GB**, as a local OpenAI-compatible server. One command installs it.
> L53: MLX through a small server in this repo,
> L104: MLX server supports streaming, `reasoning_content` and tool calls. It runs up to 4 requests at once and keeps each

## 星数曲线

```mermaid
xychart-beta
    title "TechGuardCoders/inkling2-mini-mac-recipe 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-11"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-10 3 → 2026-12-11 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `f079f46541f7` · [字段定义](../../DATASET.md)*
