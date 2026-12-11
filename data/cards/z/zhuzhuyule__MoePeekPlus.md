# zhuzhuyule/MoePeekPlus

⭐ 6 · Swift · AGPL-3.0 · 推送 2026-12-06 · [GitHub](https://github.com/zhuzhuyule/MoePeekPlus) · 个人维护 · 中文 README

**给 macOS 用户的划词 AI 解释与截图 OCR 菜单栏工作台**

基于 Swift 6/SwiftUI 的原生 macOS 菜单栏工具，提供四个并发槽位（Translate/Explain/Ask/Pure OCR），支持 7 种内置解释视角加自定义视角的划词多视角解释、截图 OCR（默认 Apple Vision 离线，可选自建 OCR 网关或 VLM）、二维码/条码识别与 5 种 OCR 后处理动作。采用 BYOK 模式，密钥存于 Keychain，支持三级 AI 路由（Fast/Advanced/翻译 + Vision）。AGPL-3.0 开源，基于 cosZone/MoePeek 深度重构演化而来，要求 macOS 15+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 4 槽并发工作台，切换标签不中断后台流式任务
- 7 种内置解释视角 + 最多 6 个自定义视角，可组合多视角请求
- 默认离线 Apple Vision OCR，支持自建网关与 VLM OCR 及自动回退
- 本地微工具集：URL 清洗、汇率/单位换算、JWT/Cron/时间戳转换等

## 适用场景

- 划词后用多个视角快速理解英文文档或术语
- 截图提取表格/公式并转 Markdown/LaTeX
- 本地 Ollama 模型实现数据不出机的 OCR 与解释
- 菜单栏内完成开发者日常小工具操作（JWT 解码、进制转换等）

## 场景标签

`OCR` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L16: **MoePeekPlus** is a lightweight, native Swift 6 macOS menu-bar workbench built for instant text selection, screens
> L22: - **4-Slot Concurrent Workbench (`Translate` / `Explain` / `Ask` / `Pure OCR`)**: Switch tabs freely without cancel
> L35:  - 3-tier routing (`Fast` / `Advanced` / `Dedicated Translation` + independent `Vision` tier) across OpenAI-compati

## 星数曲线

```mermaid
xychart-beta
    title "zhuzhuyule/MoePeekPlus 星数(近 3 点)"
    x-axis ["2026-12-06", "2026-12-09", "2026-12-11"]
    y-axis "stars" 3 --> 7
    line [4, 6, 6]
```

2026-12-06 4 → 2026-12-11 6（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `3f2ea5350e40` · [字段定义](../../DATASET.md)*
