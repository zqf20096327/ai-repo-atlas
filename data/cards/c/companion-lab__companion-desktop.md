# companion-lab/companion-desktop

⭐ 4 · TypeScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/companion-lab/companion-desktop) · [官网](https://companion-lab.github.io/) · 个人维护

**给桌面 AI agent 配上会说话会动的 3D VRM 形象**

基于 Tauri v2 的桌面应用，把 3D VRM 虚拟形象以透明悬浮层形式叠加在桌面上，作为 AI agent 的可视身体。核心很小（窗口外壳、插件系统、设置），七个预装功能插件：聊天（流式、工具循环、唤醒词）、本地 TTS（Supertonic-3）与唇形同步、本地 STT（Moonshine）、闹钟、日历、MCP 工具调用、VRM 引擎（表情、动作剪辑、口型同步）。插件可卸载与恢复，支持通过 dylib 后端与前端贡献自定义插件。需克隆插件源码并运行构建脚本下载模型权重后使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 透明桌面悬浮层承载 3D VRM 形象，回复附带动作与表情
- 七类可卸载的预装插件：聊天/TTS/STT/闹钟/日历/MCP 工具/VRM 引擎
- 本地端语音合成（Supertonic-3）与识别（Moonshine）
- 通过 stdio / streamable-HTTP 接入 MCP 工具服务器

## 适用场景

- 给我的 AI agent 加一个会说话、有表情动作的桌面形象
- 用语音和桌面对话助手设置闹钟、提醒和日程
- 通过对话调用 MCP 工具完成浏览器等任务

## 场景标签

`AI 助手` `语音合成` · 领域:对话与助手

## 证据(README 行号)

> L3: puts a 3D VRM avatar on your desktop that acts as the visual body of your AI agent. It sits as a transparent overlay
> L16: The app is a small core (window shell, plugin system, settings shell) plus seven
> L23: |💬 Chat|Streaming chat panel, 3 providers (OpenAI-compatible, Anthropic, Gemini), tool loop, wake word|

## 星数曲线

```mermaid
xychart-beta
    title "companion-lab/companion-desktop 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-22"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-21 4 → 2026-12-22 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `d652987791ea` · [字段定义](../../DATASET.md)*
