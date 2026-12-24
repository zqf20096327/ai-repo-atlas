# ryancummings/proofreader-app

⭐ 3 · AutoHotkey · MIT · 推送 2026-12-16 · [GitHub](https://github.com/ryancummings/proofreader-app) · 个人维护

**放射科医生的 AI 报告校对工具，签名前发现口述错误**

AutoHotkey v2 脚本，为放射科口述报告提供校对：语言模型读取报告，查找同音词、左右混淆、缺失否定词、错误数字或单位等口述错误，窗口列出每处错误及其修改。提供针对 PowerScribe 360 的优化版（保留模板字段、Ctrl+F12 签名集成）和任意文本口述软件的通用版。用户自带 OpenRouter API key，无服务器无账号，发送前用占位符替换姓名、日期等标识符。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 语言模型检测口述错误：同音词、左右混淆、缺失否定、错误数字/单位
- PowerScribe 360 专用版保留模板字段与格式，Ctrl+F12 集成签名流程
- 自带 OpenRouter key，无服务器，发送前以占位符替换个人标识符
- 整个程序为单个 AutoHotkey v2 文本文件，MIT 许可

## 适用场景

- 放射科医生在签名前检查口述报告的错误
- 在任意文本口述软件中校对报告文本
- 低成本按次付费的 LLM 报告校对（约每次 1-2 美分）

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L3: **Bring-your-own-API-key AI proofreading for radiology reports.**
> L26: Proofreader is a free, open-source AutoHotkey script for radiologists who dictate reports. The whole
> L35: Proofreader has no account, no subscription and no server of its own. You paste your own

## 星数曲线

```mermaid
xychart-beta
    title "ryancummings/proofreader-app 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-24"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-18 3 → 2026-12-24 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `a299ccaeb24f` · [字段定义](../../DATASET.md)*
