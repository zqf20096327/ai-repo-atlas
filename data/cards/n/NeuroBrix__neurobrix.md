# NeuroBrix/neurobrix

⭐ 71 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/NeuroBrix/neurobrix) · [官网](https://neurobrix.org) · 个人维护

**让用户在自有 GPU 上运行语言、语音、图像、视频模型的推理引擎**

NeuroBrix 是一个本地模型推理引擎，以统一的 `.nbx` 容器格式封装模型的计算图、权重与运行时默认值，同一引擎可运行 mixture-of-experts 语言模型、语音识别、语音合成与视频扩散等模型，无需为每个模型手写 pipeline。提供两条独立计算分支：默认 PyTorch 分支与基于自有张量库 nbxtensor 的 Triton 分支（可脱离 PyTorch 运行）。引擎根据机器硬件画像自动规划组件放置（单卡/多卡/流式/主机内存卸载），放不下的请求会以数据拒绝而非静默降级。模型从自建 hub 导入，支持 serve/chat/run 命令与 HTTP API。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一 `.nbx` 容器格式，54 个模型共用同一引擎与通用执行流
- Triton 引擎基于 nbxtensor 运行，无需安装 PyTorch
- 按硬件画像自动计算放置计划，`--explain-plan` 可打印计划与被否选项
- 会话级 KV 缓存与上下文压缩（旧轮次替换为模型摘要）

## 适用场景

- 在自有 NVIDIA/AMD/Intel/Apple GPU 或 CPU 上本地运行 LLM 与多模态模型
- 文本转语音、语音转文字、文生图等一次性推理任务
- 通过后台守护进程常驻模型并进行多轮对话

## 场景标签

`图像生成` `语音合成` `视频生成` `语音识别` · 领域:内容生成

## 证据(README 行号)

> L63: ## What NeuroBrix does
> L72: - **Two independent compute branches over the same container.** The default branch runs
> L93: It has two engines. The **Triton engine** (`--triton`) runs on

## 星数曲线

```mermaid
xychart-beta
    title "NeuroBrix/neurobrix 星数(近 12 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-24"]
    y-axis "stars" 70 --> 74
    line [71, 72, 73, 72, 73, 72, 71, 72, 73, 72, 71, 71]
```

2026-11-25 71 → 2026-12-24 71（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `36d2d68a70f4` · [字段定义](../../DATASET.md)*
