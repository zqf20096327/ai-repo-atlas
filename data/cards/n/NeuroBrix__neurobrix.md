# NeuroBrix/neurobrix

⭐ 71 · Python · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/NeuroBrix/neurobrix) · [官网](https://neurobrix.org) · 个人维护

**本地 GPU 推理引擎：用自有硬件运行语言/语音/图像/视频模型**

通用模型推理运行时，以统一的 .nbx 容器格式封装模型计算图、权重与运行时默认值，由同一引擎执行语言、语音、图像与视频模型（hub 上 54 个模型），提供 Triton 与 PyTorch 两条独立计算分支。根据本机硬件档案自动规划组件放置（单卡/多卡/显存流式/内存卸载），不满足的请求报错拒绝。提供 serve/chat/run/hub/doctor 等命令与 HTTP API，支持 KV 缓存与会话压缩。覆盖 NVIDIA/AMD/Intel/Apple GPU 与 CPU，Apache 2.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一 .nbx 容器与引擎，54 个模型无需按模型写 pipeline
- Triton 引擎无需 PyTorch，基于自研 nbxtensor 张量库
- 按硬件档案自动计算放置方案，--explain-plan 可查看
- KV 缓存匹配、会话压缩与上下文上限提示

## 适用场景

- 在自己的 NVIDIA/Mac/AMD GPU 上本地运行 LLM、TTS、语音识别与扩散模型
- 无需安装 PyTorch 的轻量推理部署
- 通过 serve 守护进程与 chat 命令做多轮本地对话
- 用 doctor/doctor 检查机器可运行的引擎与 GPU 可见性

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L65: - **One engine and one container format for every family it runs.** A model is shipped as
> L29: - **One engine for every family.** A mixture-of-experts language model, a speech recognizer and a video diffusion m
> L44: |CPU (x86-64 and ARM64)|Supported (PyTorch engine).|

## 星数曲线

```mermaid
xychart-beta
    title "NeuroBrix/neurobrix 星数(近 18 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17"]
    y-axis "stars" 58 --> 74
    line [59, 64, 65, 67, 70, 72, 71, 72, 73, 72, 73, 72, 71, 72, 73, 72, 71, 71]
```

2026-11-18 59 → 2026-12-17 71（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `4876ef2d1a02` · [字段定义](../../DATASET.md)*
