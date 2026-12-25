# gahingwoo/charsiu

⭐ 21 · C · GPL-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/gahingwoo/charsiu) · 个人维护

**RK356x/RK3576/RK3588 NPU 上的开源 LLM 推理运行时**

面向三代 Rockchip NPU 的开源 LLM 运行时，在主线 Linux 的 rocket 驱动上运行，执行路径不含厂商闭源库。提供对话 CLI、图片问答、Whisper 语音转录、CLIP 图文匹配、MobileNet 图像分类，并可启动 OpenAI/Anthropic 兼容端点。加载 llama/qwen/gemma/phi 等 gguf 文件，支持投机解码、int4/int8 权重与 CPU 回退开关。安装依赖 Armbian edge 内核的 rocket 支持，安装器会自检 NPU 可用性并给出修复命令。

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

- 单一运行时覆盖 RK3566/RK3568、RK3576、RK3588 三代 NPU，运行于主线 rocket 驱动
- charsiu serve 提供监听 11434 端口的 OpenAI/Anthropic 兼容端点
- 支持 gguf 文本模型、whisper.cpp 语音文件与 llama.cpp mmproj 视觉文件
- 带 bench/doctor 等管理命令与逐项 NPU/CPU 回退环境变量开关

## 适用场景

- 在 RK3588 开发板上离线运行 Qwen3 等小模型对话
- 通过兼容端点把板子当本地推理服务接入现有工具链
- 用 NPU 跑 Whisper 转录和 MobileNet 图像分类

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: One open LLM runtime for three generations of Rockchip NPU (RK3566/RK3568,
> L4: RK3576, RK3588), on the mainline Linux `rocket` driver. No vendor library is
> L125: |`charsiu serve [--port N]`|an OpenAI and Anthropic compatible endpoint|

## 星数曲线

```mermaid
xychart-beta
    title "gahingwoo/charsiu 星数(近 11 点)"
    x-axis ["2026-11-26", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-24", "2026-12-25"]
    y-axis "stars" 9 --> 22
    line [10, 11, 12, 13, 12, 15, 17, 18, 19, 21, 21]
```

2026-11-26 10 → 2026-12-25 21（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `fe40e8d11a9a` · [字段定义](../../DATASET.md)*
