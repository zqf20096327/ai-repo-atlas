# GrandeVx/QwenDive

⭐ 5 · Python · 推送 2026-12-16 · [GitHub](https://github.com/GrandeVx/QwenDive) · 个人维护

**面向 GB10 的多模态实时感知推理运行时，探索桌面交互基础设施**

C++/CUDA 编写的实验性推理运行时，面向 NVIDIA GB10（DGX Spark）。Mac 端将麦克风音频与屏幕图像经 SSH 传输至 GB10，由独立的语音与视觉编码器处理，单解码器生成响应；当出现新的语音起点或屏幕变化时，运行时可中断生成或取消待发布的决策。内置固定容量 KV 存储、FlashAttention 与自定义 CUDA 内核，LibTorch 作为 worker；提供诊断套件离线重评分实验。README 明示可靠桌面控制尚未解决：跟随点击的定位任务未完成，对陌生应用与说话者的准确性未知。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 语音与图像独立编码器 + 单有序解码器的流式管线（20 ms PCM、100 ms 语音更新、每秒最多 5 帧屏幕图）
- 调度器支持语音打断生成与屏幕变化撤销待执行的点击
- 固定容量 KV 存储、FlashAttention 与自定义 FP8 CUDA 内核
- 提供诊断套件离线重评分保存的实验

## 适用场景

- 在 DGX Spark 上研究实时多模态感知推理调度
- 复现或扩展带打断/取消机制的连续感知运行时
- 离线重评分推理实验并检查缺失的对比项

## 场景标签

`多模态` `推理引擎` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: **QwenDive is an experimental C++/CUDA inference runtime for NVIDIA GB10.** A Mac streams microphone audio and scree
> L7: Mac capture and SSH transport feed separate speech and vision encoders, then one ordered decoder on GB10.
> L17: The client, transport and replay tools can carry over to another model. The encoder graphs, token conventions and d

## 星数曲线

```mermaid
xychart-beta
    title "GrandeVx/QwenDive 星数(近 3 点)"
    x-axis ["2026-12-28", "2026-12-30", "2027-01-01"]
    y-axis "stars" 3 --> 6
    line [4, 5, 5]
```

2026-12-28 4 → 2027-01-01 5（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `55bc2e1075c0` · [字段定义](../../DATASET.md)*
