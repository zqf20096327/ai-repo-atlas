# ttlequals0/MinusPod

⭐ 608 · Python · MIT · 推送 2026-12-05 · [GitHub](https://github.com/ttlequals0/MinusPod) · [官网](minuspod.app) · 个人维护

**自托管播客广告剥离服务器：播放前自动剪掉广告**

自托管服务，指向 RSS 源、YouTube 播放列表或频道后生出去广告的替代播客源。流程：本地（faster-whisper/NVIDIA Parakeet）或远程 API 转写，LLM 标注广告段落并由二次校验确认边界，FFmpeg 执行剪切，Flask 提供修改后的源。用户修正可沉淀为跨集模式，命中重复赞助商无需再调 LLM。LLM 为可选项：设为 None 时退回音频线索、指纹、文本模式与 SponsorBlock。以 Docker（CPU/GPU 双镜像）分发，带 Web UI、REST API、密码认证与加密备份。声明仅供个人使用。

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

- LLM 标注+二次校验+可选人工复核队列（波形编辑器）的广告检测管线
- 本地转写支持 faster-whisper 与 Parakeet，可纯 CPU 或无 LLM 运行
- 修正沉淀为按播客/网络/全局作用域的广告模式，跨集复用
- 重新生成 Podcasting 2.0 标签、字幕、章节与响度归一

## 适用场景

- 订阅带赞助商口播的播客，自动生成无广告版本
- 把 YouTube 频道转成去广告的音频播客源
- 自建服务端为全家或团队成员集中处理订阅源
- 在不调用 LLM 的离线环境下依靠 SponsorBlock 与音频线索剪广告

## 场景标签

 · 领域:媒体处理/播客

## 证据(README 行号)

> L3: MinusPod is a self-hosted server that strips ads from podcasts and YouTube shows before you hit play. Point it at an
> L18: - An LLM finds ads in the transcript, a second pass verifies the cut, and an optional reviewer (it needs an LLM pro
> L27: - Or no LLM at all. With the provider set to None, MinusPod uses audio cues, fingerprints, text patterns, the cross

## 星数曲线

```mermaid
xychart-beta
    title "ttlequals0/MinusPod 星数(近 22 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 486 --> 619
    line [497, 536, 539, 542, 544, 545, 546, 547, 546, 549, 551, 554, 557, 565, 588, 589, 591, 594, 600, 602, 606, 608]
```

2026-11-06 497 → 2026-12-06 608（+111）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `ac14c2e649b7` · [字段定义](../../DATASET.md)*
