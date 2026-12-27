# chongyangzhang92-hub/codex-go

⭐ 161 · Kotlin · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/chongyangzhang92-hub/codex-go) · [官网](https://solnext.app/) · 个人维护 · 中文 README

**在 Android 上运行 Codex CLI，AI 代理操作虚拟屏幕上的应用**

一个 Android 应用（APK 分发，Android 10–17，无需 root），在手机上运行 Codex CLI 与最多四个虚拟屏幕，让 AI 代理在虚拟屏上代操作淘宝、抖音等应用，用户同时保留自己屏幕的使用；支持 Skydive 屏幕共享提问、语音控制、圈搜识图、票据整理导出 CSV、内置 Dot 云端任务代理与 17 工具个人助手。模型通过 CC Switch 选择托管或自接端点；描述声明为独立项目、与 OpenAI 无关联。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 最多四个虚拟屏幕并行执行代理任务，可暂停或接管单屏
- 通过 CC Switch 接入 DeepSeek、OpenAI、Claude、Gemini、OpenRouter 或兼容端点
- APK 内含源码，可在手机上自建预览 APK（self-build-on-device.sh）
- 圈搜本地提取线索，可仅用本地模型或发送裁剪给视觉模型

## 适用场景

- 让 AI 代理在虚拟屏上比价、询价并整理结果
- 通过语音打开应用或对话式执行跨应用任务
- 导入票据图片/PDF 并导出带来源报告的 CSV

## 场景标签

`AI 助手` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: **Let Codex use your Android apps while you keep using your phone.** Run Codex CLI and virtual screens right on your
> L110: |Compare stores|Run one to four virtual screens on compatible devices. Use `/screens` to pause a task or take cont
> L122: Dot is built into codex go for follow-ups, daily tasks, goal breakdowns, meeting preparation and scheduled check-i

## 星数曲线

```mermaid
xychart-beta
    title "chongyangzhang92-hub/codex-go 星数(近 8 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-27"]
    y-axis "stars" 134 --> 163
    line [136, 137, 141, 150, 151, 152, 157, 161]
```

2026-12-18 136 → 2026-12-27 161（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `dcf9fd57b3af` · [字段定义](../../DATASET.md)*
