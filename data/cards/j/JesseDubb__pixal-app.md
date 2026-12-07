# JesseDubb/pixal-app

⭐ 5 · Python · NOASSERTION · 推送 2026-11-27 · [GitHub](https://github.com/JesseDubb/pixal-app) · [官网](https://getpixal.com) · 个人维护

**给不懂节点图的用户的本地 AI 图像/视频/声音生成工作室**

运行在用户自己 Windows PC 上的 AI 媒体生成工作室：用自然语言描述需求，程序自动选择模型与参数配方（采样器、步数、解码器、LoRA 等）在本地显卡渲染图像、视频片段或声音，数据默认不上云。当前版本基于 Python 与 ComfyUI 运行模型，安装器约 26 MB，设置时自动检测硬件并安装/复用 ComfyUI 与模型；另提供本地 HTTP API 与 MCP 连接供脚本和 AI 助手调用。Rust 引擎正在重写中，公测未发布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 自然语言生图、改图、图生视频与语音/音乐/音效生成
- 内置参数配方保证同一请求结果一致
- 本地 HTTP API 与 MCP 连接，可被 Claude/Cursor/脚本驱动，支持每批 50 张
- 通过 Wi-Fi 或 Tailscale 从手机访问

## 适用场景

- 不学节点图直接用自然语言生图和改图
- 把静态图片变成带声音的视频片段
- 让 AI 助手通过 MCP 批量排队渲染任务
- 在无网/隐私敏感环境下本地生成媒体

## 场景标签

`图像生成` `视频生成` `语音合成` · 领域:内容生成

## 证据(README 行号)

> L16: **Pixal is a studio for AI images, video and sound that runs on your own PC.** Tell it what you
> L17: want in plain words. Pixal picks the right model and settings, renders it on your graphics card
> L54: |**Let your AI assistant drive**|A local HTTP API and an MCP connection let Claude, Cursor or your own scripts queu

## 星数曲线

```mermaid
xychart-beta
    title "JesseDubb/pixal-app 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-07"]
    y-axis "stars" 3 --> 6
    line [4, 5, 5]
```

2026-12-04 4 → 2026-12-07 5（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `9908c94e6520` · [字段定义](../../DATASET.md)*
