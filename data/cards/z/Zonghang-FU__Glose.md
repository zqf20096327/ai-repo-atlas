# Zonghang-FU/Glose

⭐ 4 · Swift · GPL-3.0 · 推送 2026-12-20 · [GitHub](https://github.com/Zonghang-FU/Glose) · 个人维护 · 中文 README

**iPhone/iPad 上的离线实时转录、双语字幕与本地 LLM 助手**

面向 iPhone 与 iPad 的端侧语音应用，提供低延迟本地语音转录、双语字幕板（含影院模式、iPad 分屏、灵动岛实时字幕）与离线本地 LLM 工作区。语音识别走 Apple Speech，并可切换至经 FluidAudio 运行在 Apple Neural Engine 上的 NVIDIA Nemotron；翻译与问答由 llama.cpp 在 Metal GPU 上以进程内方式运行 Tencent Hy-MT 与 Alibaba Qwen 小模型完成。无账号、无订阅、无遥测；模型权重不随仓库分发，由用户在应用内按需从 Hugging Face（或 HF-Mirror）下载，本地 LLM 建议设备具备 8GB+ 内存。也可 BYOK 接入 OpenAI/Anthropic 等云端 API。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 双音频源转录：麦克风拾音与 ReplayKit Broadcast Extension 内部系统音频采集
- 本地推理：Nemotron 运行于 Apple Neural Engine，Hy-MT/Qwen 经 llama.cpp 运行于 Metal GPU
- 分句拼接（NLTokenizer + 缩写保护）与零跳变单调字幕锁定机制
- iOS 内存守护：后台自动卸载 LLM 权重、避免双模型争抢内存

## 适用场景

- 会议或课程中在 iPad 上显示同步双语字幕
- 观看外文视频/直播时采集系统音频生成实时字幕
- 完全离线环境下对会议记录做总结、提问与起草回复
- 从系统任意入口导入音视频文件做端侧转录

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L19: **Glose** turns your iPhone and iPad into a low-latency local speech transcriber, bilingual subtitle board, and com
> L62: - **Hybrid ANE + Native ASR:** Runs **NVIDIA Nemotron** on the Apple Neural Engine via FluidAudio alongside streami
> L68: - **In-Process Metal GPU Inference (`llama.cpp`):** Runs **Tencent Hy-MT3 1.8B** (102-language specialized translat

## 星数曲线

```mermaid
xychart-beta
    title "Zonghang-FU/Glose 星数(近 3 点)"
    x-axis ["2026-12-16", "2026-12-20", "2026-12-25"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-16 3 → 2026-12-25 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `62ad638f1da2` · [字段定义](../../DATASET.md)*
