# Brontir/NInferno

⭐ 10 · C++ · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/Brontir/NInferno) · 组织维护

**单张 NVIDIA GPU 上的本地 LLM 推理服务器，开箱投机解码**

面向单张 NVIDIA GPU 的 LLM 推理服务器，覆盖 GeForce RTX 20 至 RTX 5090、V100 到 B300 等。按各代实测卡型预置量化、投机解码 drafter 与内核选择配置，用户给出 Hugging Face 模型名即可启动，GUI 展示上下文/并发/精度权衡。默认以 MTP ×3（DFlash ×7）投机解码，输出分布与全模型一致。限制：每进程一张卡、无层级卸载、1–8 并发、不支持 AMD/Apple/Intel/CPU 后端，另提供 OpenAI 与 Anthropic 兼容 API、GUI 与更新检查工具。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | `idea` | |

## 能力要点

- 默认投机解码（MTP、DFlash、DFlash2、Gemma 4 assistant），drafter 与深度按卡型自动选择
- 内置各代 GPU 的实测配置：量化格式、drafter 深度、每层内核选择
- 单服务器同时提供 OpenAI（/v1/chat/completions、/v1/responses）与 Anthropic（/v1/messages）兼容 API，含工具调用、结构化输出、视觉与 PDF
- --activations exact 模式输出逐 token 可复现；无遥测，网络访问逐项可关闭

## 适用场景

- 在已有的单张消费级或工作站 NVIDIA GPU 上本地跑 Qwen/Gemma/Nemotron 等模型
- 给个人或小团队的 MCP 服务器、本地应用提供 OpenAI/Anthropic 兼容推理接口
- 用测量套件在自己卡上复核已发布的性能数据

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L13: NInferno is an inference server for a single NVIDIA GPU, from a GeForce RTX 20 or a V100 up to an
> L64: - **API:** OpenAI (`/v1/chat/completions`, `/v1/responses`) and Anthropic (`/v1/messages`) on one

## 星数曲线

```mermaid
xychart-beta
    title "Brontir/NInferno 星数(近 6 点)"
    x-axis ["2026-10-23", "2026-10-31", "2026-11-06", "2026-11-08", "2026-12-21", "2026-12-22"]
    y-axis "stars" 4 --> 11
    line [5, 6, 5, 6, 10, 10]
```

2026-10-23 5 → 2026-12-22 10（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `9d5717c3c657` · [字段定义](../../DATASET.md)*
