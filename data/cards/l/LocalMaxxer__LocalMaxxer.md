# LocalMaxxer/LocalMaxxer

⭐ 216 · Rust · MIT · 推送 2026-12-22 · [GitHub](https://github.com/LocalMaxxer/LocalMaxxer) · [官网](https://LocalMaxxer.org) · 个人维护

**在 8 GB GPU 上本地离线运行 Qwen 4 的聊天与生成桌面应用**

基于 Rust 引擎加 Electron 界面的本地 AI 桌面应用，在 8 GB 显卡上以 70 tok/s 输出、240 tok/s prefill 运行 Qwen 4 35B-A3B（MoE），全程离线。功能包括聊天、PC Maxxer 计算机操作（经系统无障碍层读取窗口、由模型决定点击/输入步骤，不依赖截图与视觉模型）、把视频写成 JavaScript 程序再本地渲染为带音效配音的 MP4、以及生成 HTML/three.js 3D 内容。提供 Windows/Linux 安装包与一键脚本，macOS 需从源码构建；语音功能需另装 Whisper 语音模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 8 GB GPU 上以 70 tok/s 输出、240 tok/s prefill 运行 Qwen 4 35B-A3B
- PC Maxxer 经 UI Automation/AX/AT-SPI 无障碍层驱动鼠标键盘操作电脑
- 视频以代码方式生成：模型写 JS 动画脚本，本地渲染 1080p H.264 MP4 并合成 16 风格音乐与 40+ 音效
- 支持投机解码 Turbo 模式与 Vulkan，覆盖 NVIDIA/AMD 显卡

## 适用场景

- 无网络环境下私密使用本地大模型聊天和写代码
- 让 AI 代替自己在电脑上打开应用、点击、填写表单
- 用一块 8 GB 显卡本地生成短视频、配音配乐
- 本地生成网页与 three.js 3D 场景代码

## 场景标签

`聊天机器人` `GUI 自动化` `视频生成` `代码生成` · 领域:效率与自动化

## 证据(README 行号)

> L5:  Qwen 4 runs at 70 tok/s output and 240 tok/s prompt prefill on an 8 GB GPU, and faster on bigger ones.
> L74: **How it works.** LocalMaxxer's Rust engine reads the window you're using through the system's accessibility layer 
> L1: LocalMaxxer: Qwen 4 on your 8 GB GPU, with chat and code, PC Maxxer computer use, video generation and image generat

## 星数曲线

```mermaid
xychart-beta
    title "LocalMaxxer/LocalMaxxer 星数(近 7 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 0 --> 237
    line [4, 5, 6, 12, 16, 134, 216]
```

2026-12-18 4 → 2026-12-26 216（+212）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 low · 依据 README sha `40ba0e48d428` · [字段定义](../../DATASET.md)*
