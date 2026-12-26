# jaisurya-dev-art/rigby2d

⭐ 719 · JavaScript · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/jaisurya-dev-art/rigby2d) · [官网](https://rigby2d.com) · 个人维护

**开源 2D 骨骼动画编辑器：自动绑定、口型同步与多引擎运行时**

面向游戏与影视的 2D 骨骼动画编辑器：从分层 PSD/SVG/Aseprite 一键 AutoRig 生成骨骼与网格，提供 IK、物理约束、图编辑器、4K 影片工作区、基于本地 Whisper 的口型同步与 MediaPipe 视频动作捕捉，可渲染 PNG/WebM/MP4 并导出 JSON/.skel。核心功能全部离线可用、不依赖 AI；另提供可选 MCP 服务器接入用户自选的 AI 助手，以及九种引擎运行时（Godot/Unity/Defold/Cocos Creator 等）逐帧一致播放动画。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 分层 PSD/SVG/Aseprite 一键 AutoRig：骨骼、关节、弯曲网格与 IK
- 九个开源运行时覆盖 Godot/Unity/Defold/Cocos/Phaser/Rust 等，与编辑器逐帧一致
- 本地 Whisper 口型转录与 MediaPipe 视频驱动动画，音频不上传
- 可选 MCP 服务器与 CLI/Python 脚本支持 CI 自动化

## 适用场景

- 为游戏角色制作骨骼动画并导出到各游戏引擎
- 从分层 PSD 美术稿快速生成可编辑绑定
- 制作带口型同步与镜头的 4K 动画短片
- 通过 MCP 让 AI 助手代做绑定与重复性动画工作

## 场景标签

 · 领域:游戏与影视/动画工具

## 证据(README 行号)

> L105:  separate **MCP server** opens the same project files to an AI assistant you choose, if you want one
> L121: - **By hand.** You draw the art, you rig it and you animate it. Nothing needs AI and everything
> L143: creative tools. Rigby2D's MCP server is **not part of the editor**. It is a separate, optional

## 星数曲线

```mermaid
xychart-beta
    title "jaisurya-dev-art/rigby2d 星数(近 27 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 354 --> 752
    line [387, 397, 403, 411, 419, 434, 438, 450, 460, 471, 483, 499, 511, 524, 531, 538, 558, 569, 605, 618, 625, 641, 653, 664, 683, 707, 719]
```

2026-11-27 387 → 2026-12-26 719（+332）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `a13de6a6fbfd` · [字段定义](../../DATASET.md)*
