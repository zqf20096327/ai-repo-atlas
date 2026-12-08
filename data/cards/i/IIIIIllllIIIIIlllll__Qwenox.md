# IIIIIllllIIIIIlllll/Qwenox

⭐ 156 · C++ · AGPL-3.0 · 推送 2026-12-06 · [GitHub](https://github.com/IIIIIllllIIIIIlllll/Qwenox) · 个人维护 · 中文 README

**为 AMD Strix Halo APU 定制的本地 LLM 推理引擎**

Qwenox 是面向 AMD Strix Halo（Ryzen AI Max+ 395，gfx1151，128GB 统一内存）本地推理 Qwen3.8-Flash-Next（177B MoE）的引擎，Linux 与 Windows 均可运行。对外提供 OpenAI 兼容 API、Anthropic Messages API（流式、工具调用、图片输入）与网页控制台。关键技术包括路由专家 4-bit GPU kernel、PLE n-gram 表留盘按需读取、ngram/MTP 投机解码、分页 KV 页池与两级 prompt 缓存、1–8 路并发合批。项目已声明归档停止维护，仅供学习参考。源码需按平台编译（Linux 需 ROCm/HIP，Windows 需 Git Bash + TheRock）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 兼容 API 与 Anthropic Messages API，支持流式、工具调用、图片输入
- ngram 起草 + MTP 兜底的投机解码，默认开启
- 分页 KV 页池与两级 prompt 缓存，避免重复 prefill
- Linux 需 ROCm（HIP 7.x+），Windows 只需显卡驱动不需 ROCm

## 适用场景

- 在 128GB 统一内存 APU 上本地部署 177B MoE 模型
- 本地搭建 OpenAI/Anthropic 兼容的推理 API 服务
- 256K–512K 长上下文本地推理实验

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L17: Qwenox 是 Qwen3.8-Flash-Next（177B MoE，qwen4_exp 架构）的本地推理引擎，为 AMD Strix Halo
> L19: 对外提供 OpenAI 兼容 API 和 Anthropic Messages API（流式输出、工具调用、图片输入）以及网页控制台。

## 星数曲线

```mermaid
xychart-beta
    title "IIIIIllllIIIIIlllll/Qwenox 星数(近 21 点)"
    x-axis ["2026-10-30", "2026-10-31", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 107 --> 160
    line [121, 122, 125, 111, 133, 137, 139, 140, 141, 142, 144, 145, 147, 149, 150, 153, 154, 155, 154, 156, 156]
```

2026-10-30 121 → 2026-12-08 156（+35）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `d431f6cf9f1d` · [字段定义](../../DATASET.md)*
