# demo007x/Magpie

⭐ 40 · TypeScript · MIT · 推送 2026-12-05 · [GitHub](https://github.com/demo007x/Magpie) · [官网](https://demo007x.github.io/Magpie/) · 个人维护 · 中文 README

**macOS/Windows 划词浮条工具：选中文本即得 AI 翻译/解释/摘要**

基于 Tauri 2 + Rust + React 的划词工具：在任意应用中选中或截取文本，就地弹出浮条，提供翻译、解释、摘要（流式）等 16 个动作；支持截屏 OCR、离线词典、实体识别（链接/电话/日期），并可将结果写入 Obsidian 或 Anki。模型侧采用 BYOK：预置多个服务的一键配置，也支持任意 OpenAI 兼容端点。开发需 Rust 1.80+、Node 20+、pnpm；macOS 需辅助功能等权限，Windows 无需授权。API key 以明文存于本地 settings.json。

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

- 任意应用划词/截屏触发浮条，16 个可配置动作
- BYOK 接入 DeepSeek、OpenRouter 等预置服务及任意 OpenAI 兼容端点
- 10 条翻译通道：LLM + 9 个机器翻译引擎
- OCR 结果一键写入 Obsidian / Anki，无需插件

## 适用场景

- 阅读英文资料时划词即得翻译和解释
- 识别图片视频中的文字并直接翻译或保存
- 把选中的内容一键存入 Obsidian 日记或 Anki 卡片

## 场景标签

`OCR` · 领域:感知与多模态

## 证据(README 行号)

> L23: **Magpie (拾趣)** is a text-selection AI tool: select text in *any* app on macOS or Windows, or capture a region of t
> L72: - **BYOK model services** — bring your own API key; one-click presets for DeepSeek, Volcengine (Doubao), Zhipu, Kim

## 星数曲线

```mermaid
xychart-beta
    title "demo007x/Magpie 星数(近 18 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-13", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-07"]
    y-axis "stars" 13 --> 42
    line [15, 18, 19, 21, 22, 24, 25, 26, 25, 27, 29, 31, 33, 35, 37, 39, 40, 40]
```

2026-11-07 15 → 2026-12-07 40（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `dbc07cf3bb3f` · [字段定义](../../DATASET.md)*
