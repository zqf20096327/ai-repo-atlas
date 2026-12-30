# ganfay/spotify-ai

⭐ 5 · TypeScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/ganfay/spotify-ai) · 个人维护

**带 AI 播放列表助手与主题美化的 Spotify 桌面客户端改造包**

基于 Spicetify 的 Spotify 桌面客户端一键安装方案，由三部分组成：Spicetify 模组平台、adblockify 去广告扩展、以及本仓库的 AI Playlists 自定义应用。AI 部分支持用自然语言管理播放列表，可按语言过滤、按情绪拆分、去重与推荐，且仅在用户确认后执行更改；另提供多套主题外观（渐变、自定义背景、毛玻璃 Glass）。安装器校验下载组件校验和、不要求 API key，并提供修复与卸载路径。README 提示修改客户端与去广告可能违反 Spotify 使用条款。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自然语言管理播放列表的 AI agent（按语言过滤、按情绪拆分、推荐）
- AI 仅提议更改，需用户按钮确认后生效
- 一键安装含去广告扩展，校验组件 checksum，可重复运行修复
- 界面与安装器提示支持英/乌克兰/俄/德四种语言

## 适用场景

- 在不改动账号数据的前提下给 Spotify 桌面客户端去广告
- 用自然语言让 AI 整理和拆分播放列表
- 为 Spotify 客户端更换渐变或毛玻璃主题

## 场景标签

 · 领域:桌面工具/音乐流媒体客户端

## 证据(README 行号)

> L5: A desktop Spotify setup for Windows, macOS and Linux:
> L9: - an AI agent inside Spotify that manages your playlists in plain language;
> L25: 3. **AI Playlists** from this repository — a Spicetify custom app: duplicate finder and an AI agent that filters by

## 星数曲线

```mermaid
xychart-beta
    title "ganfay/spotify-ai 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-18", "2026-12-27", "2026-12-30"]
    y-axis "stars" 2 --> 6
    line [3, 4, 5, 5]
```

2026-12-02 3 → 2026-12-30 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `9e7c6b506df8` · [字段定义](../../DATASET.md)*
