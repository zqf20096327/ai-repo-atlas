# yoankatz/stremio-ai-subtitle-translator

⭐ 3 · JavaScript · NOASSERTION · 推送 2026-11-22 · [GitHub](https://github.com/yoankatz/stremio-ai-subtitle-translator) · 个人维护

**自托管 Stremio 插件：用 AI 翻译字幕并处理语法性别**

一个自托管的 Stremio 字幕插件：已有目标语言字幕时优先列出（OpenSubtitles、Wizdom），不存在时用 Gemini 以用户自己的 API key 翻译，翻译结果按目标语言列出供播放器自动选择。针对机器翻译常见的语法性别错误，插件向模型提供多语言平行行、AniList 角色性别表等证据，要求模型先判定说话者/受话者性别再输出译文，并给出希伯来语的性别准确率测量数据。部署需要 Node.js 服务器与 Gemini key，翻译结果缓存到磁盘，供电视端使用。仅限个人非商业使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 性别提示机制：多语言平行行+角色性别表+翻译前强制声明 m/f
- 已有字幕优先展示，AI 翻译作为独立条目按需提供
- 翻译结果持久化到磁盘并后台预翻译下一集
- 支持常规与动画 ID（kitsu/mal/anilist/anidb），内置 40 余种目标语言

## 适用场景

- 为没有目标语言字幕的电影/剧集/动画生成字幕
- 在电视端 Stremio 上观看带正确语法性别的翻译字幕
- 为小语种自建字幕翻译服务

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L7: shows that one first. When none exists, it translates one with Google's Gemini model, using
> L8: your own API key, on your own server.
> L28:  there is one), translates it with Gemini and lists it under your language, so the player

## 星数曲线

```mermaid
xychart-beta
    title "yoankatz/stremio-ai-subtitle-translator 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-07"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-11-30 3 → 2026-12-07 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `8c05df41a574` · [字段定义](../../DATASET.md)*
