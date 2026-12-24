# lorenzomp7/UsageAI

⭐ 5 · Kotlin · 推送 2026-12-24 · [GitHub](https://github.com/lorenzomp7/UsageAI) · [官网](https://github.com/lorenzomp7/UsageAI/releases/latest) · 个人维护

**为 AI 订阅用户提供用量阈值预警的 Android/Windows 应用**

一对免费客户端应用（Android 与 Windows），在用户触及各 AI 订阅服务的用量重置窗口前发出提醒。覆盖 Windows 21 个、Android 19 个服务（Claude、ChatGPT/Codex、Gemini、Cursor、Copilot 等），读取会话/周/月窗口用量与预付余额，凭据经 Android Keystore 或 Windows 凭据管理器加密存储；支持多阈值告警、消耗速度与耗尽预测、Tasker 自动化、桌面小组件、Wear OS 表盘，以及本地 JSON 接口输出用量数据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 读取 19-21 个 AI 服务的会话/周/月用量与预付余额
- 分级阈值告警（短窗口默认 80%，长周期 50/75/90%）与消耗速度、耗尽预测提醒
- 凭据分别经 Android Keystore / Windows 凭据管理器加密存储
- 提供 Android 小组件、Wear OS 表盘、Tasker/Automate 集成与 Windows 本地 JSON 服务

## 适用场景

- 在订阅窗口重置前收到接近限额的提醒
- 跟踪多个 AI 服务的预付 API 余额
- 在手机桌面/手表上查看最关键服务的剩余用量

## 场景标签

 · 领域:AI 服务用量监控工具

## 证据(README 行号)

> L11: Supported services:
> L43: |Where you see it|Notifications + Home widgets (the most critical window of each service, the most critical one on 


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `ebdf6ee56283` · [字段定义](../../DATASET.md)*
