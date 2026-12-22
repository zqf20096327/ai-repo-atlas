# dinhnguyenminhhoang/comic-video-studio

⭐ 3 · Rust · MIT · 推送 2026-12-21 · [GitHub](https://github.com/dinhnguyenminhhoang/comic-video-studio) · [官网](https://github.com/dinhnguyenminhhoang/comic-video-studio-/releases/latest) · 个人维护

**给越南语内容创作者：将漫画章节转为完整解说的 YouTube 视频**

Windows 桌面应用（Tauri 2 + Rust + React，附 Python worker、SQLite、FFmpeg）实现漫画到视频的流水线：章节导入（网页链接/zip/cbz/图片目录）、分格、文字检测与擦除、AI 读图与翻译、脚本撰写、TTS 生成（讲述/多角色配音两种模式）、1080p/540p 渲染 MP4，可输出 SRT 字幕、缩略图、推送 Google Drive 并经 OAuth 发布 YouTube。维护故事记忆（摘要与剧情压缩）。需用户提供 AI API key，自动化仅在应用运行时生效，不支持绕过 CAPTCHA。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 漫画分格、文字检测擦除、AI 翻译与脚本、TTS 到 MP4 渲染的一体化流水线
- 讲述与多角色配音两种音频模式，支持方言/语气词级设定
- API key 存入 Windows Credential Manager，支持多个 Custom Proxy 与按日/按章费用上限
- OAuth 连接 YouTube 频道，分段上传与定时发布

## 适用场景

- 把 manga/manhua/webtoon 章节批量做成越南语解说视频
- 给每个角色分配不同声音做漫画配音
- 定时追踪系列更新并自动生成新章节视频
- 生成 YouTube 标题/描述/标签建议并直接发布

## 场景标签

`语音合成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L7: Ứng dụng desktop cho Windows biến chương truyện tranh thành video tiếng Việt: tách khung, đọc và dịch thoại bằng AI,
> L16: - **AI:** hiểu ảnh, dịch, nhận diện người nói và cảm xúc, bỏ trang quảng cáo/credit.
> L20: - **Giọng đọc:** Edge TTS, VieNeu-TTS, OpenAI, Gemini hoặc API tương thích.

## 星数曲线

```mermaid
xychart-beta
    title "dinhnguyenminhhoang/comic-video-studio 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-22"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-18 3 → 2026-12-22 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `165df18bc624` · [字段定义](../../DATASET.md)*
