# igorls/comfyui-h3-editor

⭐ 140 · Python · GPL-3.0 · 推送 2026-12-17 · [GitHub](https://github.com/igorls/comfyui-h3-editor) · [官网](https://igorls.github.io/comfyui-h3-editor/) · 个人维护

**ComfyUI 内的 MiniMax H3 时间线视频编辑器，支持 Agent 自动化**

作为 ComfyUI 自定义节点安装，在 ComfyUI 内提供时间线式视频编辑：用文字描述镜头并渲染画面与同步音频，支持剪辑（裁切/变速/拼接）、最多 8 个参考图的固定角色、最长 30 秒的动作迁移、游戏精灵四向/八向循环制作，输出 MP4 或透明 WebM。依赖 ComfyUI 0.43+ 与本地 GPU 上的 H3 模型权重（起步约 54 GB，提供 16–24 GB VRAM 的 GGUF 量化方案），并附带 HTTP API、agent skill 与零依赖 Python 客户端供自动化调用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-24g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 写镜头而非连节点：文字描述生成画面与同步音频，时间线剪辑与导出
- 固定角色（8 个参考图/声音）与最长 30 秒动作迁移
- 13 个内置 H3 模型档位，支持 GGUF 量化与 4B/8B 文本编码器降低显存
- Agent-ready HTTP API、agent skill 与零依赖 Python 客户端

## 适用场景

- 在 ComfyUI 内用文字描述生成并剪辑多镜头视频
- 为视频保持固定角色形象与声音的一致性
- 通过 HTTP API 让 agent 自动完成视频制作流程
- 制作游戏角色的四向/八向行走循环精灵图

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L8: **A timeline video editor for MiniMax H3, built right inside ComfyUI.**
> L9: Write shots, render picture and synchronized sound on your own GPU, and cut them together — without wiring node grap
> L40: - **Vision AI writer** — draft or rewrite shots from your cast and reference images via local ComfyUI, OpenAI-compa
> L41: - **Agent-ready API** — automate the entire editor over HTTP with the included skill and zero-dependency Python cli

## 星数曲线

```mermaid
xychart-beta
    title "igorls/comfyui-h3-editor 星数(近 21 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 93 --> 142
    line [97, 103, 106, 110, 111, 115, 116, 120, 122, 123, 124, 127, 128, 129, 130, 129, 131, 135, 137, 138, 138]
```

2026-11-18 97 → 2026-12-17 138（+41）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `4951ed2b45ec` · [字段定义](../../DATASET.md)*
