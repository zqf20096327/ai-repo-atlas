# 404diavol-dotcom/prismation-lens

⭐ 4 · C# · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/404diavol-dotcom/prismation-lens) · 个人维护

**Windows 游戏屏幕翻译器：冻结画面取词，经自有 Gemini 学习英语**

面向 Windows 11 的免费屏幕取词翻译工具：按键冻结游戏进程，在定格画面上点击或框选文字，由内置 WebView2 窗口打开的 Gemini 网页聊天生成契合场景的解释，随后恢复游戏。程序自身免费、本地运行、无遥测，不走 API key，直接操作用户自有 Gemini 聊天页面；仅识别英文，其他语言需框选交由模型读图。仅支持单机游戏，联机可能导致掉线或反作弊封禁。发布经 GitHub Actions 构建并带 attestation 校验。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 冻结游戏进程后在定格画面上单选或多选单词取词
- 复用用户自有 Gemini 网页聊天，无需 API key
- 框选任意文字（如日文招牌）由模型读图识别
- 提供二进制发布与 build.ps1 一键源码编译

## 适用场景

- 玩单机游戏时随查生词、边玩边学英语
- 框选屏幕上非英文文本（日文招牌等）获取翻译
- 在浏览器、视频播放器等任意程序中用 Alt+` 截屏取词

## 场景标签

`OCR` · 领域:感知与多模态

## 证据(README 行号)

> L35: Я хотела создать универсальную и дешёвую программу, чтобы каждый мог учить английский в своих играх. Сама программа
> L149: I wanted to create a universal and cheap program so that everyone can learn English in their own games. The progra

## 星数曲线

```mermaid
xychart-beta
    title "404diavol-dotcom/prismation-lens 星数(近 3 点)"
    x-axis ["2026-12-28", "2026-12-30", "2027-01-01"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-28 3 → 2027-01-01 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `1e33e9fd8bb2` · [字段定义](../../DATASET.md)*
