# echem-labs/local-cut-ai

⭐ 10 · Python · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/echem-labs/local-cut-ai) · 组织维护

**本地 GPU 上从提示词生成成片的桌面视频创作应用**

Electron 桌面应用，由界面与本地引擎两部分组成：输入一个提示词或粘贴脚本，依次产出剧本、关键帧、视频片段、旁白、配乐、逐词字幕并剪辑为 MP4。运行依赖三个本地程序——FFmpeg 剪辑合成、Ollama 生成剧本与自然语言编辑、ComfyUI 在显卡上绘制/动画/配乐，首次运行可一键下载配置并按显卡推荐模型。提供 Auto 与 Review steps 两种流程、Storyboard/Player/Flowchart 三视图编辑、OpenTimelineIO/FCPXML 导出、无头远程 GPU 引擎与 MCP server。v0.1.0 为首个版本，macOS 构建未签名且未经人工测试。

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

- 一个提示词生成含剧本、关键帧、旁白、配乐、字幕的完整 MP4
- 首启读取硬件并按显卡推荐/下载各阶段模型，支持 NVIDIA/AMD/Intel 构建
- localcut CLI 与 MCP server 供脚本和 agent 驱动创建、渲染、导出
- 支持无头远程 GPU 引擎配对（pinned TLS）与 OpenTimelineIO/FCPXML 交接

## 适用场景

- 在自己的 GPU 上离线生成短视频，素材不出本机
- 对生成结果以流程图或自然语言指令做局部重渲染编辑
- 导出时间线到 DaVinci Resolve/Premiere/Final Cut Pro 继续剪辑
- 通过 CLI 或 agent 自动化批量生成与导出视频

## 场景标签

`视频生成` `图像生成` `语音合成` · 领域:内容生成

## 证据(README 行号)

> L34: LocalCut AI is a desktop app that makes a short video from a prompt, or from a script you paste in. It writes the s
> L146: The app is two parts: the window you see and the engine it starts, which holds your projects and runs the work. Bo
> L149: - Ollama writes the script and makes the changes you ask for in plain words. Any OpenAI-compatible server works in

## 星数曲线

```mermaid
xychart-beta
    title "echem-labs/local-cut-ai 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-02"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-31 10 → 2027-01-02 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `a49609148513` · [字段定义](../../DATASET.md)*
