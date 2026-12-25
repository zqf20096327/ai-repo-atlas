# codexiaoke/linetest

⭐ 7 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/codexiaoke/linetest) · [官网](https://linetest.codexiaoke.com/) · 个人维护 · 中文 README

**本地优先的 AI 视频剪辑器：用自然语言描述剪辑并预览**

面向 macOS 与 Windows 的开源视频剪辑器（Electron/FFmpeg）：在时间轴上选中片段后，通过 ACP 连接 Codex、Claude 等代理或自带 API key，由代理通过 MCP 工具检视素材并提议剪辑，用户逐项预览后接受或拒绝。支持逐字稿定位、片段锁定、SRT/VTT 字幕导出与透明 ProRes 叠加层渲染。剪辑、渲染与导出全部在本地执行；语音识别与配音需另行配置。桌面界面当前为简体中文。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 自然语言描述剪辑，逐项预览后接受或拒绝
- 通过 ACP 连接外部代理，代理用 MCP 工具检视素材并提议剪辑
- 剪辑、渲染与导出在本地运行，本地优先架构
- 导出 SRT/VTT 字幕或透明 ProRes 4444 叠加层

## 适用场景

- 用对话方式剪辑访谈、旅行或产品演示素材
- 按逐字稿或时间范围精确定位要修改的镜头
- 锁定满意镜头后让代理只改其余部分
- 为成片生成字幕或单独渲染叠加层

## 场景标签

 · 领域:视频编辑/创作工具

## 证据(README 行号)

> L3:  Edit video in plain language. Preview the cut before you commit to it.
> L14: Linetest is an open-source video editor for macOS and Windows. Connect Codex, Claude or your own model, select a cl
> L90: The desktop app connects to agents over ACP (Agent Client Protocol). Agents use MCP (Model Context Protocol) tools 

## 星数曲线

```mermaid
xychart-beta
    title "codexiaoke/linetest 星数(近 3 点)"
    x-axis ["2026-12-16", "2026-12-19", "2026-12-25"]
    y-axis "stars" 5 --> 8
    line [6, 7, 7]
```

2026-12-16 6 → 2026-12-25 7（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `883f01db5591` · [字段定义](../../DATASET.md)*
