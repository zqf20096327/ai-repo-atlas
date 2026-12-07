# lyracode-app/Lyra-Code

⭐ 64 · Kotlin · AGPL-3.0 · 推送 2026-12-06 · [GitHub](https://github.com/lyracode-app/Lyra-Code) · [官网](https://lyracode.app) · 个人维护 · 中文 README

**Android 上的 AI 全栈开发应用：Agent 在本机 Linux/Termux 里写码构建调试**

将 Android 设备转变为 AI 辅助全栈开发环境的 Android 应用。核心是可调用工具的 Agent：在应用自管的 PRoot Linux 环境（支持 Debian/Ubuntu/Alpine rootfs）或既有 Termux 环境中搜索与编辑项目文件、安装工具链、执行命令、构建测试、启动服务并调试。接入 OpenAI 兼容、Anthropic、Gemini API；另提供 Sora 代码编辑器、MCP 客户端/服务端、SSH/WebDAV/FTP、内嵌 HTTP 预览服务器、设备交互（Shizuku/无障碍）与 ComboLite 插件系统。源码以 Gradle 从源码构建，需 JDK 17 与 Android SDK。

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

- Agent 通过 proot_command 与 run_command 在 PRoot Linux/Termux 中编辑、构建、测试、调试代码
- 支持导入 Debian/Ubuntu/Alpine rootfs，多 Linux 环境共存与共享终端
- MCP 客户端/服务端、SSH、WebDAV/FTP、Skills 导入与 ComboLite 插件系统
- 设备交互模式结合 Shizuku Shell、无障碍控制与图像识别验证操作结果

## 适用场景

- 在手机上让 AI Agent 搭建工具链并完成前后端开发、构建与调试
- 在无 Termux 的情况下用 PRoot Linux 运行 Debian/Ubuntu/Alpine 工具链
- 复用既有 Termux 包与脚本，让 Agent 直接调用现有工作区
- 通过桌面浏览器访问手机上的会话并上传文件协同操作

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L17: Lyra Code turns an Android device into an AI-assisted full-stack development environment. Its core is not just chat
> L29: - **Agent-driven coding loop:** use OpenAI-compatible, Anthropic, or Gemini APIs to search, read, edit, and review 
> L63: 2. Open **Settings > PRoot Linux**, then download Debian or import a compatible rootfs. No Termux installation is r

## 星数曲线

```mermaid
xychart-beta
    title "lyracode-app/Lyra-Code 星数(近 12 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-18", "2026-11-27", "2026-11-29", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07"]
    y-axis "stars" 48 --> 65
    line [49, 56, 55, 56, 57, 59, 60, 61, 62, 63, 64, 64]
```

2026-11-07 49 → 2026-12-07 64（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `07647e958c4a` · [字段定义](../../DATASET.md)*
