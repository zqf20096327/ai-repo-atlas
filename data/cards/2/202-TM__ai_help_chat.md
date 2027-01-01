# 202-TM/ai_help_chat

⭐ 3 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/202-TM/ai_help_chat) · [官网](https://github.com/202-TM/ai_help_chat/releases/latest) · 个人维护 · 中文 README

**本地隐私优先的微信/QQ 聊天回复助手，仅生成候选供人工发送**

面向微信与 QQ 用户的本地优先 AI 回复助手，提供 Windows（纯 PySide6）桌面端与 Android 独立客户端。Windows 端通过 UIA 只读当前打开的单个微信 4.x 聊天窗口（QQ 支持主窗口与独立窗识别，OCR 兜底），Android 端通过 NotificationListenerService 获取通知上下文；对接用户自配的模型 API 生成候选回复。支持多轮参谋对话、联系人长期记忆（需手动存入）、8 种表达人格与 4 档攻略强度。两端均为「一键复制 → 用户确认发送」，不自动发消息、不申请无障碍权限。提供 Releases 安装包与源码运行方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 微信 4.x 单窗口 UIA 直读（约 180ms，零大文件扫描），OCR 兜底
- 多轮参谋对话与联系人长期记忆，8 种表达人格 + 4 档攻略强度
- DPAPI/Keystore 密钥加密、SSRF 拦截与发送前默认脱敏
- 仅复制候选回复，绝不自动发送、不申请无障碍权限

## 适用场景

- 在 PC 微信/QQ 聊天时获取候选回复文案并手动发送
- 在 Android 手机上独立读取通知上下文生成回复建议
- 按联系人维护关系画像与长期偏好记忆
- 通过局域网 AES-GCM 加密同步多设备聊天历史

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L11: **AI Help Chat（efHelpme）** 是由 202.TM 打造的开源本地隐私优先 **微信与 QQ** AI 聊天养成与回复助手，提供 **Windows 桌面端（纯 PySide6）** 与 **独立 Andro
> L87: 不需要，Android APK 可完全独立运行（通过通知监听获取选中好友上下文并直连你配置的模型 API）。只有想把电脑上的多天历史补齐到手机时才需要局域网临时配对。若 Android 13–16 系统通知授权开关呈灰色，在应用弹

## 星数曲线

```mermaid
xychart-beta
    title "202-TM/ai_help_chat 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-01"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2027-01-01 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `65288b5dbccd` · [字段定义](../../DATASET.md)*
