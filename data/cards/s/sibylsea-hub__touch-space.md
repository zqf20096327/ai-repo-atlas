# sibylsea-hub/touch-space

⭐ 131 · Swift · NOASSERTION · 推送 2026-11-22 · [GitHub](https://github.com/sibylsea-hub/touch-space) · 个人维护 · 中文 README

**让 AI 陪伴模型感知手机屏幕触摸的前端触摸记录库**

将手机屏幕作为触感记录仪：记录手指数量、位置、力度与速度，结合水纹/皮肤画面效果与震动反馈，并把触摸轨迹翻译成描述身体感觉的文本段（<touch>），随用户消息一起发给模型。提供网页版（translate.js、touch-surface.js，无第三方依赖）、iOS Swift Package 和安卓 Kotlin 参考代码，支持与文字合并发送及停手两秒自动发送两种模式。许可证为 PolyForm Noncommercial，禁止商业用途。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 触摸轨迹翻译成 <touch> 文本段并入用户消息发送
- 网页端仅两个 JS 文件，不依赖第三方库
- iOS 原生支持震动强弱随力度变化与页面变形
- 提供 AGENTS.md 供 Coding Agent 辅助接入

## 适用场景

- 给自己的 AI 聊天前端加入触摸互动功能
- 让陪伴类模型收到描述触摸的身体感觉文本
- 快速体验触摸翻译效果

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L18: ## 这件事要在前端里做
> L46: 整个触摸功能（记录触摸、水纹和皮肤效果、震动、翻译）由 `translate.js` 和 `web/touch-surface.js` 提供，不依赖任何第三方库。最小的可运行示例是 `web/demo.html`：把仓库下载下来，
> L121: |`translate.js`|翻译规则：把一批触摸翻译成一段话，有屏幕、上半身、下半身（成人向）三套说法。想修改说法、增加其他部位，修改这里的 `place()`|测试过|

## 星数曲线

```mermaid
xychart-beta
    title "sibylsea-hub/touch-space 星数(近 7 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-12", "2026-12-20", "2026-12-22", "2026-12-23"]
    y-axis "stars" 123 --> 132
    line [124, 126, 127, 128, 129, 131, 131]
```

2026-12-04 124 → 2026-12-23 131（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `223cc4b988cb` · [字段定义](../../DATASET.md)*
