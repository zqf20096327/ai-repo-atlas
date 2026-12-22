# FanyinLiu/Nexus

⭐ 22 · TypeScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/FanyinLiu/Nexus) · [官网](https://github.com/FanyinLiu/Nexus/releases/latest) · 个人维护 · 中文 README

**本地优先的 Live2D 桌面 AI 伙伴，常驻桌面可对话记忆**

基于 Electron + React + TypeScript 的桌面 AI 伙伴应用：以 Live2D 角色常驻桌面（内置 Mao、Haru、Hiyori），支持文字与可选语音对话，本机维护长期记忆并做夜间矛盾检测与降权整理。默认文本链路走本地 Ollama（qwen3:8b），也可接 DeepSeek 等云端 API，密钥留在本机；搜索、天气、提醒等辅助功能需用户明确授权。提供 Windows/macOS/Linux 安装包，均未签名，首次启动需手动确认；无自动更新，需从 GitHub Releases 手动升级并校验 SHA-256。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Live2D 角色常驻桌面，支持导入 Cubism 模型并预检资源
- 默认本地 Ollama 文本链路（127.0.0.1:11434/v1 + qwen3:8b），可切换 DeepSeek/OpenAI-compatible
- 长期记忆本机存储，夜间整理检测矛盾并降权，原始桌面内容不进模型
- 授权制辅助功能（搜索、天气、提醒），可确认、可停止、可审计

## 适用场景

- 在桌面常驻一个可对话的 Live2D AI 伙伴
- 本地运行模型、API 密钥不出本机的隐私对话
- 授权后让伙伴提供提醒、搜索等轻量帮助

## 场景标签

`AI 助手` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L5: Nexus 是一个 **本地优先的 AI 桌面伙伴**。
> L17: - **桌宠形象**：伙伴以 Live2D 常驻桌面，而不是只存在于聊天记录里。内置形象是 Mao、Haru 和 Hiyori，默认是 Mao。导入 Cubism 模型会在激活前检查资源；缺动作或表情仍可显示并说明限制。
> L111: - 新安装默认走 Ollama 文本链路：`http://127.0.0.1:11434/v1` + `qwen3:8b`；如果已有 DeepSeek API Key，可以直接切换到 DeepSeek + `deepseek-f

## 星数曲线

```mermaid
xychart-beta
    title "FanyinLiu/Nexus 星数(近 3 点)"
    x-axis ["2026-11-23", "2026-12-10", "2026-12-22"]
    y-axis "stars" 20 --> 23
    line [21, 22, 22]
```

2026-11-23 21 → 2026-12-22 22（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `e28487495edb` · [字段定义](../../DATASET.md)*
