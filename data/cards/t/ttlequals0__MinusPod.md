# ttlequals0/MinusPod

⭐ 627 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/ttlequals0/MinusPod) · [官网](minuspod.app) · 个人维护

**自托管播客/YouTube 服务：播放前用转录加 LLM 剪广告**

MinusPod 是一个自托管服务器，指向 RSS 订阅源、YouTube 播放列表或频道后生成去广告后的替代订阅源。工作流程：本地（faster-whisper 或 NVIDIA Parakeet）或远程 API 转录音频，LLM 在转录文本中标记广告段并二次核验，FFmpeg 完成剪切，Flask 服务修改后的订阅源。用户的边界修正会被学习为模式，后续命中无需再调用 LLM；也可设为无 LLM 模式仅按已学习模式与 SponsorBlock 标记剪切。部署方式为 Docker compose（CPU/GPU 两种镜像），仅限个人使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- LLM 检测广告加二次核验与低置信度剪切的人工审核队列
- 支持 faster-whisper、NVIDIA Parakeet 本地转录或远程 Whisper/Groq/OpenAI API
- 可完全不用 LLM 运行：仅按学习到的模式与 SponsorBlock 标记剪切
- 提供 Web UI、REST API、gPodder 与 Audiobookshelf 同步、OPML 导入导出

## 适用场景

- 在播客客户端收听前自动去除赞助段与片头片尾广告
- 把 YouTube 频道转成纯音频播客订阅源
- 已有常用播客模式库时以零 LLM 成本运行
- 在家庭服务器上自托管管理多个播客订阅源

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L3: MinusPod is a self-hosted server that strips ads from podcasts and YouTube shows before you hit play. Point it at an
> L66: - Without an LLM (provider None): MinusPod cuts only ads it already knows or that something else marks.

## 星数曲线

```mermaid
xychart-beta
    title "ttlequals0/MinusPod 星数(近 23 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 542 --> 634
    line [549, 551, 554, 557, 565, 588, 589, 591, 594, 600, 602, 606, 608, 610, 611, 614, 618, 619, 620, 622, 624, 626, 627]
```

2026-11-19 549 → 2026-12-18 627（+78）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `a6f76f6b7c4f` · [字段定义](../../DATASET.md)*
