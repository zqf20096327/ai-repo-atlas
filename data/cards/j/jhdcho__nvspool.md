# jhdcho/nvspool

⭐ 5 · Python · Apache-2.0 · 推送 2026-12-14 · [GitHub](https://github.com/jhdcho/nvspool) · 个人维护

**Apple Silicon 本地推理运行时：用 NVMe 换出 MoE 专家，6–10 GB 内存跑 26B–56B 模型**

面向 Apple Silicon Mac 的 MoE 推理运行时：将每 token 必用权重留在内存，路由专家与查找表驻留 SSD，通过固定大小 per-layer 池绕过页缓存读取，从而在 6–10 GB 内存运行 26B–56B 模型。基于 Apple MLX/mlx-lm 与 4-bit MLX 检查点。提供三种使用方式：本机 OpenAI 兼容服务器（127.0.0.1:11500，供 OpenCode/Cline/Continue/Open WebUI 及任意 OpenAI SDK 接入）、同端口离线浏览器聊天应用、终端聊天。仅支持 Apple silicon（macOS），实测于 M4 Max 36 GB，16 GB 为预期最低配置尚未测试；状态为 0.1 开发中。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- NVMe-spooled 专家流式读取，6–10 GB 内存运行 26B–56B MoE 模型
- OpenAI 兼容服务器（127.0.0.1:11500）+ 离线浏览器聊天 + 终端聊天三种方式
- top4/top6/top2/exact/fill71 五种专家替换策略，exact 与 mlx-lm 逐 token 一致
- 支持 LM Studio/Hugging Face 已下载模型共享副本，免重复占用磁盘

## 适用场景

- 在 16–24 GB 内存 Mac 上运行 20–40B 参数本地模型
- 为 OpenCode、Cline、Continue、Open WebUI 提供本地 OpenAI 兼容后端
- 开发时保持容器、IDE 等工具可用的同时运行大模型推理

## 场景标签

`推理引擎` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L3: NVSpool is an NVMe-spooled mixture-of-experts (MoE) runtime for Apple silicon Macs — run 26B–56B
> L9: You can use it three ways: as an OpenAI-compatible server on `127.0.0.1:11500` (for OpenCode, Cline,
> L22: Status: 0.1, in development. Apple silicon only. Tested on an M4 Max with 36 GB; 16 GB is the

## 星数曲线

```mermaid
xychart-beta
    title "jhdcho/nvspool 星数(近 3 点)"
    x-axis ["2026-12-09", "2026-12-12", "2026-12-16"]
    y-axis "stars" 2 --> 6
    line [3, 5, 5]
```

2026-12-09 3 → 2026-12-16 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `8e8090eead12` · [字段定义](../../DATASET.md)*
