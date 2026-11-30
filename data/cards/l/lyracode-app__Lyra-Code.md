# lyracode-app/Lyra-Code

⭐ 61 · Kotlin · AGPL-3.0 · 推送 2026-11-28 · [GitHub](https://github.com/lyracode-app/Lyra-Code) · [官网](https://lyracode.app) · 个人维护 · 中文 README

**在 Android 上运行 AI Agent 的全栈开发环境（PRoot/Termux）**

Lyra Code 将 Android 设备变为 AI 辅助的全栈开发环境：Agent 可在应用自管的 PRoot Linux 环境或既有 Termux 环境中编辑项目、安装工具链、执行命令、构建测试、启动服务与调试。支持 OpenAI 兼容、Anthropic、Gemini API，提供 Sora Editor 代码编辑、MCP 客户端/服务器、Web 访问、GUI 图形转发等配套工具。通过源码构建 APK（需 JDK 17 与 Android SDK），最低支持 Android 8.0。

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

- Agent 通过 proot_command/run_command 在 Linux/Termux 中执行编码循环（搜索、编辑、diff、TODO 计划）
- 两条本地执行路径：应用内 PRoot Linux 与 Termux RUN_COMMAND 集成
- 设备交互：浮窗聊天结合 Shizuku Shell 与无障碍控制操作应用
- 内置 HTTP/HTTPS 迷你服务器预览静态站点并查看请求/JS 错误日志

## 适用场景

- 在手机上让 Agent 搭建工具链并完成构建、测试、调试
- 复用已有 Termux 包与脚本让 Agent 代为执行命令
- 在移动端调试带 GUI 的 Linux 项目
- 通过桌面浏览器远程接入手机上的会话

## 场景标签

`编码 Agent` `AI 助手` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L17: Lyra Code turns an Android device into an AI-assisted full-stack development environment. Its core is not just chat
> L29: - **Agent-driven coding loop:** use OpenAI-compatible, Anthropic, or Gemini APIs to search, read, edit, and review 

## 星数曲线

```mermaid
xychart-beta
    title "lyracode-app/Lyra-Code 星数(近 12 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-10-30", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-18", "2026-11-27", "2026-11-29", "2026-11-30"]
    y-axis "stars" 48 --> 62
    line [50, 51, 52, 49, 56, 55, 56, 57, 59, 60, 61, 61]
```

2026-10-28 50 → 2026-11-30 61（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `6ec37ffdf338` · [字段定义](../../DATASET.md)*
