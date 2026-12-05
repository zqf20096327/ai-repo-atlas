# dungna13/wav2video

⭐ 3 · Python · MIT · 推送 2026-12-03 · [GitHub](https://github.com/dungna13/wav2video) · 个人维护

**给内容创作者的纯 Python AI 纪录片/B-Roll 视频生成工作室（9:16 与 16:9）**

以代码驱动的短视频生产管线：输入自由主题、声明式 script.json 或整本书，自动生成多分段脚本、从 YouTube 抓取并筛选无字幕 4K B-Roll、Smart Crop 9:16 追踪主体，配离线 F5-TTS 越南语声音克隆与 -14 LUFS 混音（EQ、自动 Ducking、Cross-fade）。脚本生成依赖 Gemini API；书源走 SQLite 本地 RAG（e5-small+FTS5）。提供 CLI 与 Windows/Linux/macOS 桌面 App，输出自动压缩 ≤20MB 并附带 TikTok 发布文案。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 两步脚本（Outline→Expand+字数守卫）按各 TTS 真实语速定字数
- 离线 F5-TTS 声音克隆（纯 CPU 多线程，0 API 费用）与 Edge-TTS 10+ 在线音色
- _is_cut_usable 多层帧过滤剔除黑帧、模糊与原字幕帧
- Book RAG 混合检索（e5-small 向量+FTS5 BM25）每日从书中取材生成视频

## 适用场景

- 批量产出 9:16 短纪录片用于 TikTok/Shorts/Reels
- 把整本书变成每日知识视频系列
- 用 JSON 声明式脚本完全控制每句解说与 B-Roll 关键词
- 不懂代码者通过桌面 App 一键生成视频

## 场景标签

`视频生成` `语音合成` `RAG` · 领域:内容生成

## 证据(README 行号)

> L8:  Biến một chủ đề tự do, file kịch bản khai báo (.json), hoặc cả cuốn sách thành phim tài liệu ngắn 9:16 chuẩn điện ả
> L177: |**Đạo diễn AI (LLM)**|Google Gemini Thinking / Cascade|Soạn kịch bản điện ảnh, gợi ý từ khóa B-roll|
> L178: |**Nhân bản giọng Offline**|F5-TTS (DiT + Vocos 24kHz)|Clone giọng tiếng Việt mộc 0đ API, chạy 100% CPU|

## 星数曲线

```mermaid
xychart-beta
    title "dungna13/wav2video 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-05"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-03 3 → 2026-12-05 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `b485a2aa2406` · [字段定义](../../DATASET.md)*
