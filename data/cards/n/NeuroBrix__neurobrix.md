# NeuroBrix/neurobrix

⭐ 71 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/NeuroBrix/neurobrix) · [官网](https://neurobrix.org) · 组织维护

**在自有 GPU 上运行语言/语音/图像/视频模型的本地推理引擎**

NeuroBrix 是一个本地模型推理引擎：模型以 .nbx 容器格式打包（含计算图、权重与运行时默认值），单一引擎通过一组通用执行流运行混合专家语言模型、语音识别、语音合成与视频扩散等模型，Hub 提供 65 个模型。默认走 PyTorch 计算分支，也可用 `--triton` 走自研 nbxtensor 张量库（无需 PyTorch）；根据硬件画像自动计算组件放置方案（单卡/多卡/流式/卸载主存），放不下的请求会带数据报错。支持 NVIDIA/AMD/Intel/Apple GPU 与 CPU，覆盖 Linux、Windows、macOS。Apache 2.0。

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

- 单一引擎与 .nbx 容器格式运行语言、语音、图像、视频模型（Hub 65 个模型）
- 两条独立计算分支：PyTorch 引擎与自研 Triton/nbxtensor 引擎，可互相校验
- 放置方案由引擎自动计算，`--explain-plan` 输出方案与被拒备选
- 支持 NVIDIA/AMD/Intel/Apple GPU 及 x86-64/ARM64 CPU

## 适用场景

- 在本地 GPU 上运行 LLM 对话与语音/图像生成
- 在没有 PyTorch 的机器上用 Triton 引擎推理
- 多卡或显存受限环境下自动规划模型放置方案

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L31: - **No PyTorch underneath, if you want.** **NeuroBrix Engine 0.8** is the inference core of the
> L66: - **One engine and one container format for every family it runs.** A model is shipped as
> L73: - **Two independent compute branches over the same container.** The default branch runs

## 星数曲线

```mermaid
xychart-beta
    title "NeuroBrix/neurobrix 星数(近 11 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-26", "2026-12-30", "2027-01-01"]
    y-axis "stars" 69 --> 74
    line [72, 73, 72, 71, 72, 73, 72, 71, 70, 71, 71]
```

2026-12-03 72 → 2027-01-01 71（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `88a0a830b2eb` · [字段定义](../../DATASET.md)*
