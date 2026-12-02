# ttlequals0/MinusPod

⭐ 594 · Python · MIT · 推送 2026-12-01 · [GitHub](https://github.com/ttlequals0/MinusPod) · [官网](minuspod.app) · 个人维护

**自托管播客去广告服务器：播放前自动剪除广告**

自托管服务器，订阅 RSS 播客源或 YouTube 频道/播放列表，在用户收听前完成广告检测与剪切：本地转录（faster-whisper、Parakeet）或远程 API，LLM 在转录文本中定位广告段落并二次校验，FFmpeg 执行剪切后重新发布 RSS。支持音频线索、指纹、跨下载差分与 SponsorBlock 标记等多种检测手段；人工修正沉淀为跨集 pattern，重复广告无需再次 LLM 调用。LLM 可选（LLM_PROVIDER=none），无 LLM 时仅 SponsorBlock 覆盖 YouTube。提供 Web UI、REST API、加密备份与口令认证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- LLM 检测广告 + 二次校验 + 可选复核者确认边界
- 人工修正转为跨集 pattern，重复广告免 LLM 调用
- 支持 LLM_PROVIDER=none 的无 LLM 运行模式
- 剪切后重新生成 RSS 与 Podcasting 2.0 标签

## 适用场景

- 自托管订阅播客，收听前自动去除广告
- 把 YouTube 频道转成无广告的播客源
- 管理大量订阅源并按源设置不同处理模式

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L3: MinusPod is a self-hosted server that strips ads from podcasts and YouTube shows before you hit play. Point it at an
> L18: - An LLM finds ads in the transcript, a second pass verifies the cut, and an optional reviewer (it needs an LLM pro
> L53: The transcriber turns the episode into text, an LLM marks the ad segments, FFmpeg cuts them, and Flask serves the m

## 星数曲线

```mermaid
xychart-beta
    title "ttlequals0/MinusPod 星数(近 22 点)"
    x-axis ["2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02"]
    y-axis "stars" 488 --> 603
    line [512, 513, 515, 519, 497, 536, 539, 542, 544, 545, 546, 547, 546, 549, 551, 554, 557, 565, 588, 589, 591, 594]
```

2026-10-30 512 → 2026-12-02 594（+82）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `0cb8d24527a7` · [字段定义](../../DATASET.md)*
