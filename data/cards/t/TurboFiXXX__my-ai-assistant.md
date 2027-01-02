# TurboFiXXX/my-ai-assistant

⭐ 3 · Python · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/TurboFiXXX/my-ai-assistant) · [官网](https://github.com/TurboFiXXX/my-ai-assistant/releases/latest) · 个人维护

**Windows 本地个人 AI 助手：本地模型+记忆+文档+语音**

面向 Windows 用户的开源本地 AI 助手（俄/英双语界面），通过 Ollama 运行 Qwen3:8B 提供本地聊天，SQLite 存储长期记忆并支持语义检索，可读取 PDF/DOCX/XLSX 等文档，Vosk 离线语音输入与 TTS 朗读。提供 Tauri 2 新界面与 PySide6+PyInstaller 经典构建。安全机制包括文件操作预览确认、程序白名单、审计日志；不支持任意命令执行与内置联网搜索。核心永久免费，未来按 Open Core 提供付费服务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 通过 Ollama 本地运行 Qwen3:8B，无需云端依赖
- SQLite 长期记忆与本地语义搜索，支持查看与编辑记忆条目
- Vosk 离线语音输入 + Windows TTS 朗读，模型内置于安装包
- 白名单程序启动、一次性令牌确认与审计日志的安全机制

## 适用场景

- 在本地电脑上与 LLM 聊天而不上传数据
- 让助手记住个人长期事实并在对话中引用
- 离线语音与本地助手对话并朗读回复
- 通过 Home Assistant 白名单语音控制灯光等设备

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L9: **My AI Assistant (Алекс)** — открытый персональный ИИ-ассистент для Windows. Локальная работа на вашем компьютере, 
> L43: - **Локальный чат** с Qwen3:8B через Ollama (или облачной моделью через API-ключ), потоковый ответ, история диалого

## 星数曲线

```mermaid
xychart-beta
    title "TurboFiXXX/my-ai-assistant 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `50a0747c6593` · [字段定义](../../DATASET.md)*
