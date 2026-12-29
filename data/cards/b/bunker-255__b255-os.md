# bunker-255/b255-os

⭐ 3 · 推送 2026-12-16 · [GitHub](https://github.com/bunker-255/b255-os) · [官网](https://os.bunker-255.com) · 个人维护 · 中文 README

**Android 手机上的 AI 可编辑 Linux 桌面启动器**

面向 Android 设备的桌面启动器（home launcher），内置 rootless Ubuntu 24.04 ARM64（proot 一键安装）、Wayland 合成器与 OWL v32 声明式 UI 引擎。所有组件（部件、抽屉、迷你应用、动态壁纸）均为纯文本 .owl 文件，用户通过语音或文本让接入的 AI coding agent（如 Claude Code、Codex、Gemini CLI）在设备上修改界面，热重载在 1 秒内完成。提供 APK 安装包，无需 root 或解锁 bootloader；.owl 文件出错时仅隔离在单个卡片内并自动回退。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 所有 UI 组件为纯文本 .owl 文件，AI agent 可编辑并 <1s 热重载
- rootless Ubuntu 24.04 ARM64 一键安装（proot + Wayland），支持 apt-get/mise
- 内置 Wayland 合成器，Linux 应用以独立窗口出现在 Android Recents
- 支持 Claude Code、Codex、Gemini CLI、Copilot CLI、Qwen 等多种 agent 与本地语音输入

## 适用场景

- 在 Android 手机上运行 Ubuntu Linux 环境并安装开发工具
- 用自然语言或语音让 AI agent 重设计手机桌面与小组件
- 在折叠屏设备上使用专用布局管理 Linux 应用窗口

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L43:  01 · AI-Editable Everything
> L53:  Plug in Claude Code, Codex, Gemini CLI, Copilot, OpenCode, Qwen, or Pi . Speak via local Android STT, navigate wit
> L105: |**AI Agents**|Claude Code, Codex, Gemini CLI, Copilot CLI, OpenCode, Grok, Qwen, Pi (`AGENTS.md` auto-context)|

## 星数曲线

```mermaid
xychart-beta
    title "bunker-255/b255-os 星数(近 2 点)"
    x-axis ["2026-12-26", "2026-12-29"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-26 3 → 2026-12-29 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `5cc44a69e08a` · [字段定义](../../DATASET.md)*
