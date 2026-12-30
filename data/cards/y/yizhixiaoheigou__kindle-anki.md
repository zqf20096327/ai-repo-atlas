# yizhixiaoheigou/kindle-anki

⭐ 10 · Lua · NOASSERTION · 推送 2026-12-26 · [GitHub](https://github.com/yizhixiaoheigou/kindle-anki) · [官网](https://kindle-anki.craftworklab.com) · 个人维护 · 中文 README

**在越狱 Kindle 上用 KOReader 复习 Anki 卡组的插件**

KOReader 插件：在越狱 Kindle 上学习 Anki `.apkg` 卡组（简答、选择、填空、图片卡）。导入通过手机/电脑浏览器扫码完成，转换在浏览器内进行；无 Wi-Fi 时可用离线转换器页面或 USB 传输。复习调度用基于天的 SM-2 算法，进度保存在 Kindle 本地。可选 AI 功能：对卡片生成解释，请求直发 `/v1/chat/completions`，预填 DeepSeek 端点。需已越狱并安装 KOReader 的 Kindle；不含越狱方法，且非官方 Anki、不兼容 AnkiWeb。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 浏览器扫码导入 .apkg，转换在浏览器端完成，Kindle 不解包 Anki 文件
- 提供离线 HTML 转换器，无需安装、可 USB 传输
- 基于天的 SM-2 调度与四档评分，进度保存在 Kindle
- 可选 AI 解释：预填 DeepSeek 端点，请求直发 /v1/chat/completions，支持图片 base64

## 适用场景

- 在 Kindle 墨水屏上复习已有的 Anki 卡组
- 无 Wi-Fi 环境下用离线转换器加 USB 导入卡包
- 学习时让 AI 对卡片内容生成解释

## 场景标签

 · 领域:教育/学习工具

## 证据(README 行号)

> L7: Kindle Anki is a KOReader plugin that studies Anki `.apkg` decks (short-answer,
> L104: ## Optional AI
> L119: Requests go straight to `/v1/chat/completions`; card images are sent along as

## 星数曲线

```mermaid
xychart-beta
    title "yizhixiaoheigou/kindle-anki 星数(近 6 点)"
    x-axis ["2026-10-18", "2026-10-23", "2026-10-27", "2026-11-06", "2026-12-25", "2026-12-30"]
    y-axis "stars" 5 --> 11
    line [6, 7, 8, 7, 10, 10]
```

2026-10-18 6 → 2026-12-30 10（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `9566edd1b38c` · [字段定义](../../DATASET.md)*
