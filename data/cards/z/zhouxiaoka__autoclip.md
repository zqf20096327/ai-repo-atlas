# zhouxiaoka/autoclip

⭐ 25,803 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/zhouxiaoka/autoclip) · [官网](https://autoclip.tv/) · 个人维护 · 中文 README

**本地优先的 AI 长视频切短视频桌面工具，含 MCP 服务**

开源桌面工具，将播客、访谈、直播回放、课程等长视频自动剪成适配抖音、小红书、TikTok、Reels、Shorts、Bilibili 的竖屏/横屏短视频：选取片段、说话人跟踪、9:16 重构图、烧录字幕、生成封面与发布文案，并提供发布日历排期。剪辑与渲染在本机运行，支持自带 API key 或配合 Ollama / LM Studio + Whisper / SenseVoice 完全离线；另提供 CLI 与 MCP server 供 AI 编码代理调用。macOS 提供 Homebrew Cask 安装包，Windows 提供未签名安装包，也支持 Docker 自托管。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地优先剪辑渲染，无需上传队列与订阅费
- 支持 Ollama / LM Studio + Whisper / SenseVoice 离线运行与无 key 示例模式
- MCP server 与 Claude Code 插件，可供 AI 代理在终端直接剪辑
- 100+ 字幕样式库、Style Cloner 风格克隆与 .autoclip-style.zip 便携样式包

## 适用场景

- 把播客/访谈长视频一键切成竖屏短视频并生成字幕封面
- 直播回放导入或连接 OBS 批量产出高光切片
- 通过 Claude Code 等 AI 代理在终端自动化剪辑流程
- 为不同平台生成多语言翻译字幕并排期发布

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L7: **The open-source OpusClip alternative** — local-first AI clipping for **podcasts, interviews, and gaming streams** 
> L26: Drop in a link, local video, or **live stream replay** — AutoClip finds the best moments, tracks the speaker, burns
> L28: **Local-first by design:** cutting and rendering run directly on your computer with no upload queues and no monthly

## 星数曲线

```mermaid
xychart-beta
    title "zhouxiaoka/autoclip 星数(近 27 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 18974 --> 26423
    line [19594, 20686, 21461, 22062, 22331, 22622, 23075, 23621, 23785, 23864, 23982, 24101, 24215, 24281, 24429, 24501, 24582, 24690, 24776, 24847, 24934, 24993, 25053, 25216, 25402, 25737, 25803]
```

2026-12-02 19,594 → 2027-01-01 25,803（+6,209）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `bfced327bb44` · [字段定义](../../DATASET.md)*
