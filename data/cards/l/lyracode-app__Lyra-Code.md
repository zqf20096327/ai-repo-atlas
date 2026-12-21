# lyracode-app/Lyra-Code

⭐ 68 · Kotlin · AGPL-3.0 · 推送 2026-12-20 · [GitHub](https://github.com/lyracode-app/Lyra-Code) · [官网](https://lyracode.app) · 组织维护 · 中文 README

**把 Android 设备变成 AI 编程开发环境的终端应用**

Lyra Code 是一款 Android 应用，通过两条执行路径在设备本地运行 AI Agent：应用内管理的 PRoot Linux 环境（可下载 Debian 种子或导入 Ubuntu/Alpine 等 rootfs），或调用已有 Termux 安装的 RunCommandService。Agent 可读写文件、执行命令、安装工具链、构建测试、启动服务与调试，支持 OpenAI 兼容/Anthropic/Gemini API、MCP 客户端/服务器、Web 远程访问、设备交互（无障碍+Shizuku）。构建需 JDK 17 与 Android SDK，从源码编译 APK。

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

- App 内 PRoot Linux 与外部 Termux 双执行路径，可共存
- Agent 编码循环：文件搜索/编辑/审查、命令执行、diff 检查、TODO 计划、网页搜索与 Skills
- 内置 HTTP/HTTPS 服务器用于前端/后端预览并输出请求与 JS 错误日志
- 设备交互：浮窗对话结合 Shizuku Shell、无障碍控制与图像识别（需视觉模型）

## 适用场景

- 在手机上让 AI Agent 编写、构建和调试项目
- 复用已有 Termux 包、脚本和工作区继续开发
- 通过浏览器在桌面端同步操作手机上的会话与文件

## 场景标签

`编码 Agent` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L17: Lyra Code turns an Android device into an AI-assisted full-stack development environment. The Agent works inside an
> L29: - **Agent coding loop:** OpenAI-compatible, Anthropic or Gemini APIs; search, read, edit and review files, run comm

## 星数曲线

```mermaid
xychart-beta
    title "lyracode-app/Lyra-Code 星数(近 12 点)"
    x-axis ["2026-11-22", "2026-11-27", "2026-11-29", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-09", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-19", "2026-12-21"]
    y-axis "stars" 58 --> 69
    line [59, 60, 61, 62, 63, 64, 65, 64, 65, 66, 68, 68]
```

2026-11-22 59 → 2026-12-21 68（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `b1191d95ffea` · [字段定义](../../DATASET.md)*
