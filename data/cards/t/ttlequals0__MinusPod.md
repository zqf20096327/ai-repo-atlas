# ttlequals0/MinusPod

⭐ 663 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/ttlequals0/MinusPod) · [官网](https://minuspod.app) · 个人维护

**自托管服务器：在播放前移除播客与 YouTube 广告**

自托管服务器，处理用户添加的 RSS 源、YouTube 频道/播放列表/视频，输出可在播客客户端订阅的剪辑后源。流程为转写（本地 faster-whisper/Parakeet 或远程 API）→ LLM 标记广告段（复核与边界审查验证）→ FFmpeg 剪切 → Flask 重新发布 RSS。支持 Docker 部署（CPU/GPU 镜像）与 Apple Silicon Mac 应用；YouTube 路径依赖 yt-dlp 与 SponsorBlock 标记，LLM 为可选项。学习到的广告模式可按播客/网络/全局作用域共享。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- LLM 广告检测配验证与边界复查，不确定剪辑进入人工审核队列
- 本地转写支持 faster-whisper/Parakeet，远程支持 whisper.cpp/Groq/OpenAI/OpenVINO
- YouTube 经 yt-dlp 下载并以 SponsorBlock 标记剪辑，LLM 为可选补充
- OPML 导入导出、REST API、定时备份、密码认证与加密密钥

## 适用场景

- 把播客 RSS 源变成自动去广告的订阅源
- 将 YouTube 频道转为去广告的播客源
- 在无公网入口的家庭服务器上通过 Culvert 中继对外提供源

## 场景标签

 · 领域:媒体工具/自托管服务

## 证据(README 行号)

> L3: MinusPod removes ads from podcasts and YouTube videos on your own server. Add an RSS feed, YouTube channel, playlist
> L5: For podcasts, transcribe locally with faster-whisper or Parakeet, or use a remote API. Choose Claude, Ollama, OpenRo
> L52: The transcriber turns the episode into text. An LLM marks the ad segments. FFmpeg cuts them, and Flask serves the m

## 星数曲线

```mermaid
xychart-beta
    title "ttlequals0/MinusPod 星数(近 26 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 596 --> 669
    line [602, 606, 608, 610, 611, 614, 618, 619, 620, 622, 624, 626, 627, 630, 640, 641, 645, 647, 648, 650, 651, 652, 658, 662, 663, 663]
```

2026-12-04 602 → 2027-01-02 663（+61）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `c9c28fae54ef` · [字段定义](../../DATASET.md)*
