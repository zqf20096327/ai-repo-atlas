# Tuna285/custom-of-lyrics-plus

⭐ 18 · JavaScript · LGPL-2.1 · 推送 2026-12-13 · [GitHub](https://github.com/Tuna285/custom-of-lyrics-plus) · 个人维护

**Spicetify 歌词查看器定制版，提供 AI 歌词翻译与注音**

基于 Spicetify 官方 lyrics-plus 的个性化构建：逐字卡拉OK滚动、分栏专辑封面、Kawarp WebGL2 背景、YouTube 视频背景。通过 Google Gemini API（或 OpenAI 兼容端点）翻译歌词，支持 9 种目标语言、6 种翻译风格、越南语人称映射；本地用 Kuroshiro/OpenCC/pinyin-pro 等生成注音。歌词源覆盖 AMLL TTML、Musixmatch、LRCLIB、网易云等。安装依赖先装 Spicetify，Windows 提供一键 PowerShell 脚本，也支持手动复制到 CustomApps 目录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | LGPL-2.1 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Google Gemini API（或 OpenAI 兼容端点）歌词翻译，9 种目标语言
- 多 API Key 轮换与配额故障转移，后台预翻译下一首
- 逐字卡拉OK解析 AMLL TTML、Musixmatch richsync、LRCLIB 与本地 Enhanced LRC
- 本地注音：Furigana/Romaji/Romaja/Pinyin（Kuroshiro、OpenCC、pinyin-pro）

## 适用场景

- 在 Spotify 客户端里查看带逐字卡拉OK效果的歌词
- 把日/韩/中歌词翻译成越南语等 9 种语言阅读
- 学外语时查看罗马音、假名或拼音注音
- 编辑并永久保存个人歌词修改与备份

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L10: > A personalized **Lyrics Plus** build for Spicetify featuring word-by-word karaoke, a split artwork column, WebGL 
> L27: Connects to Google Gemini API (or any OpenAI-compatible endpoint) to translate lyrics naturally.

## 星数曲线

```mermaid
xychart-beta
    title "Tuna285/custom-of-lyrics-plus 星数(近 4 点)"
    x-axis ["2026-12-01", "2026-12-05", "2026-12-27", "2026-12-30"]
    y-axis "stars" 17 --> 20
    line [18, 19, 18, 18]
```

2026-12-01 18 → 2026-12-30 18（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `ebe9945a2dc3` · [字段定义](../../DATASET.md)*
