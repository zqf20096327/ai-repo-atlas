# google-deepmind/liveav_bench

⭐ 11 · Python · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/google-deepmind/liveav_bench) · 组织维护

**评测实时看视频对话助手的基准：流式送视频并按三大支柱打分**

Google DeepMind 发布的评测基准，用数分钟真实第一人称/屏幕共享视频（含用户语音、打断、旁聊）以 64ms 音频块与 1fps 视频帧实时流式输入被测模型，考察自然轮替、视觉问答与主动提醒、首音频延迟三支柱（权重 40/40/20），以加权几何平均给出 0-100 分卡。流程覆盖下载磁带、校验、流式推理、词级转写、LLM 评审打分与纯标准库离线重算；mock 客户端与 mock 评审可无 API key 干跑。视频帧提取需自行安装 ffmpeg。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Natural/Smart/Fast 三支柱与加权几何平均 0-100 指数
- 实时流式会话：16kHz 64ms 音频块 + 1fps 视频帧，支持打断与多 worker 并行
- mock 客户端与 mock 评审可无 API key 纯标准库运行
- 官方数值绑定指定评审模型与 Silero v6 VAD，偏离设置会发出不可比警告

## 适用场景

- 测试全双工音视频助手在真实打断场景下的轮替表现
- 对比不同实时模型在视觉问答与响应延迟上的指标
- 离线复算与对比多次评测运行的分数与置信区间

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L10: The benchmark reports a 0-100 scorecard alongside detailed metrics across three
> L24: > **Status:** tapes, validation, download, streaming inference against Gemini
> L108: ### 3. Stream tapes to a live model

## 星数曲线

```mermaid
xychart-beta
    title "google-deepmind/liveav_bench 星数(近 3 点)"
    x-axis ["2026-12-24", "2026-12-31", "2027-01-02"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-12-24 10 → 2027-01-02 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `a67b05fa2c9f` · [字段定义](../../DATASET.md)*
