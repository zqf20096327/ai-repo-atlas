# demo007x/Magpie

⭐ 41 · TypeScript · MIT · 推送 2026-12-07 · [GitHub](https://github.com/demo007x/Magpie) · [官网](https://demo007x.github.io/Magpie/) · 个人维护 · 中文 README

**macOS/Windows 划词即取 AI 翻译/解释/总结的悬浮条工具**

面向日常大量阅读与处理文本的用户：在任意应用中划词或截屏，就地弹出悬浮条，流式返回翻译、解释、总结结果，并自动识别链接、电话、日期等实体一键处置。采用 BYOK 模式接入模型服务（DeepSeek、Kimi、Qwen、OpenAI 等预设及任意 OpenAI 兼容端点），另配九种机器翻译通道、离线词典、本地 OCR、结果写入 Obsidian/Anki。技术栈为 Tauri 2 + Rust + React；macOS 需辅助功能等权限，API key 目前明文存于本地 settings.json。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 任意应用划词触发悬浮条，十六种动作流式返回结果
- BYOK 接入 DeepSeek/Kimi/Qwen/OpenAI 等及任意 OpenAI 兼容端点
- 屏幕区域截取配合端侧 OCR，一步完成识别后翻译/解释/总结
- 结果一键写入 Obsidian 日记/任务/知识卡，或经 AnkiConnect 存入 Anki

## 适用场景

- 阅读英文资料时划词即时翻译和解释，不用切换应用
- 把图片、视频、扫描件里的文字截取出来直接识别处理
- 剪藏网页片段到 Obsidian 或制作 Anki 单词卡
- 从一段文字中一键提取链接、电话、日期并生成日历事件

## 场景标签

`OCR` · 领域:感知与多模态

## 证据(README 行号)

> L23: **Magpie (拾趣)** is a text-selection AI tool: select text in *any* app on macOS or Windows, or capture a region of t
> L72: - **BYOK model services** — bring your own API key; one-click presets for DeepSeek, Volcengine (Doubao), Zhipu, Kim
> L165: Released under the MIT license.

## 星数曲线

```mermaid
xychart-beta
    title "demo007x/Magpie 星数(近 17 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-09", "2026-12-11"]
    y-axis "stars" 17 --> 43
    line [19, 21, 22, 24, 25, 26, 25, 27, 29, 31, 33, 35, 37, 39, 40, 41, 41]
```

2026-11-12 19 → 2026-12-11 41（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `3826d05f67d2` · [字段定义](../../DATASET.md)*
