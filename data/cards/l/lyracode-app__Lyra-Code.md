# lyracode-app/Lyra-Code

⭐ 68 · Kotlin · AGPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/lyracode-app/Lyra-Code) · [官网](https://lyracode.app) · 个人维护 · 中文 README

**Android 上的插件化 AI Agent 应用，集成多模型对话与设备自动化**

运行于 Android 的插件式 AI Agent 应用，把多模型聊天、工作区文件管理、PRoot Linux/Termux 命令执行、网页搜索与浏览器自动化、跨应用设备自动化、邮件/SSH/云存储、定时任务、媒体生成等能力收敛到一个工作区，由自然语言与工具调用驱动。扩展机制包括 MCP 客户端/服务端、Skills、子代理、记忆与 ComboLite 插件。需自行配置模型提供商 API；从源码构建需 JDK 17 与 Android SDK，最低支持 Android 8.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MCP 客户端/服务端、Skills、子代理与 ComboLite 插件扩展机制
- 应用内 PRoot Linux（Debian/Ubuntu/Alpine）与外接 Termux 双模式
- 无障碍+Shizuku Shell+可选 Root 的设备级自动化，执行结果经验证
- 桌面浏览器 Web 访问，同步聊天、历史、上传与设置

## 适用场景

- 手机上一站式完成搜索、文件整理、邮件、服务器管理等任务
- 通过自然语言自动化操作其他 Android 应用
- 在 Android 上运行 Linux 工具链并开发、构建软件项目
- 从桌面浏览器远程操控手机上的 Agent

## 场景标签

`浏览器自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L17: Lyra Code is a full-featured, plugin-based AI Agent app that runs on Android. It brings capabilities usually spread
> L28: - **Plugin-based and extensible:** MCP client and local MCP server mode, Skills, sub-agent orchestration, memory, c
> L64: 1. Add a model provider and select a model. OpenAI-compatible, Anthropic and Gemini API formats are supported, and 

## 星数曲线

```mermaid
xychart-beta
    title "lyracode-app/Lyra-Code 星数(近 12 点)"
    x-axis ["2026-11-25", "2026-11-27", "2026-11-29", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-09", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-19", "2026-12-24"]
    y-axis "stars" 58 --> 69
    line [59, 60, 61, 62, 63, 64, 65, 64, 65, 66, 68, 68]
```

2026-11-25 59 → 2026-12-24 68（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `5d17bc50d51a` · [字段定义](../../DATASET.md)*
