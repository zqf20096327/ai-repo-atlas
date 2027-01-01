# aosama/astronomical

⭐ 35 · Rust · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/aosama/astronomical) · [官网](https://getastronomical.com) · 组织维护

**给 Mac 用户的本地 AI 工作室：内存限额内运行大模型**

面向 Apple silicon Mac 的开源 AI 工作室，用户设定 RAM 上限后即可运行超出该上限的稀疏 MoE 模型：常驻热点专家，其余专家按需从 SSD 流式读取且不降低量化精度。功能含聊天、多标签 Document Canvas、Print & PDF 导出、FLUX.2 本地图像生成、Whisper 本地语音听写、YouTube 转录与整文档阅读，并在 127.0.0.1:6732 提供 OpenAI 与 Anthropic 兼容本地 API。限制：仅支持 macOS 14+ 与 M 系列芯片，模型需另行下载且各自带上游许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内存上限机制：`astro_expert_cache` 常驻热点专家，其余从 SSD 流式读取
- 在 127.0.0.1 提供 OpenAI 与 Anthropic 本地 API（流式/工具/视觉/嵌入/语音）
- Observatory 实时展示每层 RAM 与 SSD 的专家分布及内存压力
- 本地 FLUX.2 Klein/Qwen-Image 图像生成与 Whisper 听写，数据不出本机

## 适用场景

- 在小内存 Mac 上私下运行较大的 MoE 模型聊天
- 为本地编码 agent 提供 OpenAI/Anthropic 兼容 API 后端
- 本地生成图像、PDF 导出与语音听写
- 用 Observatory 监控模型内存占用与 token 速度

## 场景标签

`聊天机器人` `图像生成` `语音识别` · 领域:对话与助手

## 证据(README 行号)

> L7: Free, open-source AI studio for Apple silicon Macs. Tell Astronomical how much memory it may use, pick a model, and 
> L81: Astronomical serves both the **OpenAI** and **Anthropic** local APIs at `http://127.0.0.1:6732/`—including chat wit
> L119: - **Full model quality:** Streaming experts from SSD never lowers quantization precision—you get the exact weights

## 星数曲线

```mermaid
xychart-beta
    title "aosama/astronomical 星数(近 8 点)"
    x-axis ["2026-12-02", "2026-12-04", "2026-12-07", "2026-12-18", "2026-12-20", "2026-12-26", "2026-12-31", "2027-01-01"]
    y-axis "stars" 27 --> 36
    line [28, 29, 31, 32, 33, 34, 35, 35]
```

2026-12-02 28 → 2027-01-01 35（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `c647a2035cb5` · [字段定义](../../DATASET.md)*
