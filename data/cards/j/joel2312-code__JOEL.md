# joel2312-code/JOEL

⭐ 15 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/joel2312-code/JOEL) · 个人维护

**个人电脑语音助手：语音控制桌面、邮件、日历与网页任务**

以 Python 编写的桌面语音助手，通过唤醒词、点击或键入交互，结合 Iron-Man 风格 HUD 显示系统状态与对话。功能覆盖应用/文件/窗口控制、Gmail 与 Outlook 日历读写、提醒与例程、屏幕视觉问答、文档问答、Excel/Word 编辑（带备份与撤销）、长期记忆与语音识别。AI 部分可配置 10+ 提供商或本地模型（Ollama/LM Studio），支持密钥轮换。风险操作默认弹出确认对话框，个人数据留在本地。通过各平台安装脚本部署，需 Python 3.10+ 与至少一个 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 唤醒词、语音 ID、可打断的免提交互
- 10+ AI 提供商可切换，密钥自动轮换，支持 Ollama/LM Studio 全离线运行
- 桌面控制、邮件日历、屏幕视觉、文档问答等集成能力
- 安全规则：风险操作默认拒绝确认，敏感信息永不输入或存储

## 适用场景

- 用语音打开应用、管理文件与窗口
- 语音读取邮件与日程并生成每日简报
- 向屏幕或本地文档提问
- 离线场景下用本地模型驱动助手

## 场景标签

`AI 助手` `语音 Agent` `文档问答` · 领域:对话与助手

## 证据(README 行号)

> L5: Say **"Hey Joel"**, click the arc reactor, or just type. He opens apps and files, controls your windows and volume,
> L25: |🧠 **Any AI brain**|10+ providers plus local models, with automatic key rotation when one hits its limit.|
> L89: |`groq`|Groq|Free tier. Also used for speech recognition, web search and screen vision.|

## 星数曲线

```mermaid
xychart-beta
    title "joel2312-code/JOEL 星数(近 4 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-27", "2026-12-28"]
    y-axis "stars" 12 --> 16
    line [13, 14, 15, 15]
```

2026-12-16 13 → 2026-12-28 15（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `fc401547f9e2` · [字段定义](../../DATASET.md)*
