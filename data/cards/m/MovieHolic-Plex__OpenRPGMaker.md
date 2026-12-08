# MovieHolic-Plex/OpenRPGMaker

⭐ 12 · TypeScript · NOASSERTION · 推送 2026-12-06 · [GitHub](https://github.com/MovieHolic-Plex/OpenRPGMaker) · [官网](https://openrpgmaker.com) · 组织维护

**给创作者的 AI 辅助像素 JRPG 制作引擎**

OPRN Studio 是内置 AI 助手的瓦片式 JRPG 制作工具：用 16px 像素瓦片绘制地图、配置事件与回合侧视战斗，可在编辑器内即时试玩并导出为网页游戏发布到 OPRN PLAY。助手从自然语言生成地图、村庄、地下城、事件与对话，通过 Google（Gemini）或 ChatGPT（Codex）账号登录使用，无需 API key。编辑器为 source-available（SUL 许可），导出的运行时为 MIT。提供 Windows 安装包与 Linux AppImage；macOS 需用 Node.js 24 从源码运行。项目以 SQLite 加资产文件形式保存。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI 助手从自然语言生成地图、村庄、地下城、事件与对话（L58）
- 分层瓦片地图、地形高度/悬崖、角色/技能/物品/敌人数据库与事件命令系统（L61）
- 支持导出网页游戏并发布到 OPRN PLAY，导出播放器 MIT 许可（L64）
- 编辑器支持英文/中文/日文/韩文四种语言（L65）

## 适用场景

- 通过描述文字快速生成 JRPG 地图与 NPC
- 制作并发布可在浏览器/手机上玩的像素 RPG
- 用内置资产商店的免费瓦片、立绘与音乐搭建游戏

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L25: **OPRN Studio is a tile-based JRPG maker with an AI assistant built in.**
> L58: |🤖 **AI assistant**|Builds maps, villages, interiors, dungeons, events and dialogue from plain language. Sign in wi
> L64: |🌐 **Play anywhere**|Test-play inside the editor, export a web game, publish it on OPRN PLAY. The exported player i

## 星数曲线

```mermaid
xychart-beta
    title "MovieHolic-Plex/OpenRPGMaker 星数(近 4 点)"
    x-axis ["2026-11-29", "2026-12-03", "2026-12-05", "2026-12-08"]
    y-axis "stars" 9 --> 13
    line [10, 11, 12, 12]
```

2026-11-29 10 → 2026-12-08 12（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `85f96a85d76b` · [字段定义](../../DATASET.md)*
