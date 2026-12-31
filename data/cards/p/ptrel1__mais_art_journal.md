# ptrel1/mais_art_journal

⭐ 15 · Python · AGPL-3.0 · 推送 2026-11-22 · [GitHub](https://github.com/ptrel1/mais_art_journal) · 个人维护 · 中文 README

**MaiBot 聊天机器人的多接口绘图插件，支持云端 API 与本地 ComfyUI**

基于 MaiBot 插件系统的生图插件：提供 /dr 命令、自然语言画图/改图、自拍生成与风格预设，接入 OpenAI 兼容服务、NovelAI、Gemini、豆包、DashScope、魔搭、ComfyUI 等接口。带 WebUI 控制台管理模型配置与页面绘图，辅助 LLM 负责提示词优化、尺寸选择与发布判断。支持额度管理、图片撤回、与 MaiTrace 联动的定时自拍和主动分享，并向其他插件暴露 generate_image API。依赖 Python 3.12+、MaiBot 1.3.11+，采用 AGPL-3.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 10 种接口格式：OpenAI 兼容、NovelAI、Gemini、豆包、DashScope、ComfyUI 本地工作流等
- /dr 命令与自然语言画图、改图、自拍，支持风格预设与图生图
- WebUI 控制台管理模型配置、页面绘图与自定义背景
- 额度管理、撤回、MaiTrace 日程联动自拍与主动分享，并提供 generate_image 插件间 API

## 适用场景

- 给 MaiBot 聊天机器人加上画图和自拍能力
- 通过聊天命令或自然语言生成和修改图片
- 接入本地 ComfyUI 工作流作为聊天 bot 的生图后端
- 群聊场景下按额度与日程自动分享图片

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L20: 支持 OpenAI 兼容服务、NovelAI、Gemini、豆包、百炼、ComfyUI 等接口，可配合 MaiTrace 自动自拍与主动分享。
> L118: |`/dr 画一只猫`|根据描述生成图片，附图时自动判断图生图|
> L177: |`openai`|OpenAI / 硅基流动 / Grok / NewAPI 等|通用 `/images/generations` 接口|

## 星数曲线

```mermaid
xychart-beta
    title "ptrel1/mais_art_journal 星数(近 2 点)"
    x-axis ["2026-12-01", "2026-12-31"]
    y-axis "stars" 14 --> 16
    line [15, 15]
```

2026-12-01 15 → 2026-12-31 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `c72c1d0986ed` · [字段定义](../../DATASET.md)*
