# bravekingzhang/text2video

⭐ 1,049 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/bravekingzhang/text2video) · 个人维护 · 中文 README

**用 Markdown 源文件编写与渲染视频的本机工具**

将视频工程表示为可读、可运行、可提交 Git 的 Markdown 文件，通过 videomd 命令进行校验、编译为 JSON、渲染 MP4/SRT 与渲染报告，并带本机 Web 工作台（时间线定位、单帧预览、360p 试播、镜头复用）。基础分段、配音之外的离线功能无需模型、GPU 或 API Key；配音、图片生成与自然语言修改需另行配置，模型只在显式操作时调用。提供 Docker 方式与桌面窗口可选安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 视频源文件为 Markdown，支持 check/compile/render/format/patch 等命令链
- 镜头级复用：修改后仅重算改动部分，报告 reused 项
- 工作台在本机运行，两个示例无需模型、GPU 或 API Key
- 提供 MCP 接入 Coding Agent 的可选扩展（pip install -e '.[agent]'）

## 适用场景

- 用文本编辑器或 Python 程序化地编写和修改视频镜头
- 把视频源文件纳入 Git 做版本管理与协作
- 在无 GPU 环境下渲染程序化动画与配音视频

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L3: 一份可以读、可以运行、可以提交到 Git 的视频源文件。改一句字幕，保留其余镜头。你可以用文本编辑器、Python 或 AI 来改同一份作品。
> L20: 访问 127.0.0.1:5001。第一次启动会创建骑车示例。点击时间线定位源码，拖动进度条看单帧，点击试播生成 360p 视频。导出会生成 MP4、SRT 和渲染报告。工作台在本机运行，两个示例无需模型、GPU 或 API Ke
> L55: 模型只在显式操作时调用。配音、生成图片和自然语言修改需要另行配置，详见使用手册。默认的 `draft` 为本地分段和标题卡，示例中的骑车动画是手写的程序化场景。

## 星数曲线

```mermaid
xychart-beta
    title "bravekingzhang/text2video 星数(近 2 点)"
    x-axis ["2026-12-23", "2026-12-26"]
    y-axis "stars" 1048 --> 1050
    line [1049, 1049]
```

2026-12-23 1,049 → 2026-12-26 1,049（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `ca51f149dad5` · [字段定义](../../DATASET.md)*
