# baker-jp/kaiwa

⭐ 8 · JavaScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/baker-jp/kaiwa) · 个人维护

**本地运行的日语口语 AI 陪练桌面应用**

Kaiwa 是一个 Windows 桌面应用，用户对着麦克风说日语，应用在本地完成语音识别与语音合成后由 AI 生成回复并朗读；带记忆功能延续上次对话，支持屏幕分享提问、语音复习 Anki 卡片、桌面宠物模式（Live2D 角色）与插件扩展。语音识别和合成在本机运行，AI 部分由用户自选的模型服务提供（可能产生费用）。提供 Windows 安装包，无 Node.js 需求；仅支持 Windows，标注为早期 alpha，尚未在多台 PC 上测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 语音识别与语音合成在本地 PC 运行，AI 服务由用户自选
- 语音复习 Anki 卡片与屏幕分享提问
- Live2D 桌面宠物模式，角色可走动、坐在窗口上
- 插件系统支持自定义功能（棋盘游戏、Home Assistant 等）

## 适用场景

- 在家练习日语口语对话，无需预约真人语伴
- 用语音复习 Anki 单词卡片
- 想要一个桌面 Live2D 角色陪伴并用语音交互
- 通过屏幕分享向 AI 提问看到的内容

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L7: **Early alpha** · Windows only · Free app. Your AI provider may charge for use.
> L11: Talk into your mic and she answers out loud in Japanese. She remembers what you talked about last time.
> L81: Speech recognition and voice synthesis run on your PC. Your chosen AI receives your words as text, relevant memorie

## 星数曲线

```mermaid
xychart-beta
    title "baker-jp/kaiwa 星数(近 2 点)"
    x-axis ["2026-12-30", "2026-12-31"]
    y-axis "stars" 7 --> 9
    line [8, 8]
```

2026-12-30 8 → 2026-12-31 8（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `685f904efdab` · [字段定义](../../DATASET.md)*
