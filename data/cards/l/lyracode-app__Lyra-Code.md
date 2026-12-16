# lyracode-app/Lyra-Code

⭐ 66 · Kotlin · AGPL-3.0 · 推送 2026-12-15 · [GitHub](https://github.com/lyracode-app/Lyra-Code) · [官网](https://lyracode.app) · 组织维护 · 中文 README

**Android 上的 AI 全栈开发环境：Agent 在设备端写码、构建、调试**

将 Android 设备转为 AI 辅助全栈开发环境的应用。核心机制是 Agent 在两条本地执行路径中工作：应用自管的 PRoot Linux 环境（内置 PRoot 引擎，可下载 Debian 种子或导入 Ubuntu/Alpine rootfs）或既有 Termux 环境（经 RunCommandService 执行命令并返回退出码/输出）。Agent 通过 OpenAI 兼容、Anthropic 或 Gemini API 读取/编辑文件、执行命令、检查 diff、联网搜索并使用 Skills。支持 MCP 客户端/服务端、Web 访问、设备交互（需无障碍权限与视觉模型）。非 VM、非 root、非安全边界。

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

- Agent 在 PRoot Linux 或 Termux 环境内编辑、构建、测试、调试代码
- 接入 OpenAI 兼容/Anthropic/Gemini API 驱动编码循环
- MCP 客户端/服务端、可导入 Skills、Web 桌面端同步访问
- PRoot Linux GUI 图形转发到 Android 页面

## 适用场景

- 在手机上用自然语言驱动 Agent 完成前后端项目的编码与调试
- 在 PRoot Linux 中搭建 Debian/Ubuntu/Alpine 工具链并跑开发服务
- 复用既有 Termux 包和脚本，让 Agent 调用现有工作区
- 通过桌面浏览器远程操作手机上的开发会话

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L17: Lyra Code turns an Android device into an AI-assisted full-stack development environment. Its core is not just chat
> L29: - **Agent-driven coding loop:** use OpenAI-compatible, Anthropic, or Gemini APIs to search, read, edit, and review 

## 星数曲线

```mermaid
xychart-beta
    title "lyracode-app/Lyra-Code 星数(近 12 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-27", "2026-11-29", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-09", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 56 --> 67
    line [57, 59, 60, 61, 62, 63, 64, 65, 64, 65, 66, 66]
```

2026-11-17 57 → 2026-12-16 66（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `75b2a35347b4` · [字段定义](../../DATASET.md)*
