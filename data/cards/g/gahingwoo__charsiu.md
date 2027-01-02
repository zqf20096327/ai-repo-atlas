# gahingwoo/charsiu

⭐ 27 · C · GPL-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/gahingwoo/charsiu) · 个人维护

**在瑞芯微 RK 系列 NPU 上运行 LLM 的开源推理运行时**

面向 RK3566/RK3568、RK3576、RK3588 SoC 的本地 LLM 运行时，通过主线内核的 rocket 驱动使用 NPU，执行路径不含厂商库；读取 llama.cpp 的 gguf 文件。除文本对话外，还支持图片问答（视觉模型）、Whisper 语音转录、CLIP 图文匹配、MobileNet 图像分类，并提供 OpenAI/Anthropic 兼容端点（charsiu serve）。安装途径包括 apt 包、curl 安装脚本（从源码构建）与 releases 页的 .deb。限制：RK3576 上 int4 权重相比 CPU 有质量损失；无内核 NPU 支持时退回 CPU 运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 rocket 驱动在 RK3566/RK3568、RK3576、RK3588 NPU 上运行语言模型
- 读取 llama.cpp 使用的 gguf 文件，加载 llama/qwen2/qwen3/gemma3/gemma4/phi3/smollm3
- 提供 OpenAI 和 Anthropic 兼容端点（charsiu serve）
- 附带 Whisper 转录、CLIP 图文匹配与 MobileNet 图像分类工具

## 适用场景

- 在 RK3576/RK3588 开发板上本地离线跑小模型对话
- 通过 OpenAI 兼容端点给板上应用提供推理服务
- 在 NPU 上做语音转录、图片问答或图像分类

## 场景标签

`语音识别` `推理引擎` · 领域:感知与多模态

## 证据(README 行号)

> L3: charsiu runs language models on the NPU of Rockchip SoCs: RK3566/RK3568, RK3576
> L115: |`charsiu serve [--port N]`|the OpenAI and Anthropic compatible endpoint|
> L146: `charsiu serve` listens on port 11434 (ollama's) on every network interface,

## 星数曲线

```mermaid
xychart-beta
    title "gahingwoo/charsiu 星数(近 15 点)"
    x-axis ["2026-12-04", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-24", "2026-12-26", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 9 --> 28
    line [10, 11, 12, 13, 12, 15, 17, 18, 19, 21, 24, 25, 26, 27, 27]
```

2026-12-04 10 → 2027-01-02 27（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `c79fea4c1823` · [字段定义](../../DATASET.md)*
