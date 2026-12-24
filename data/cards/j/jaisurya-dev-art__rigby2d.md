# jaisurya-dev-art/rigby2d

⭐ 683 · JavaScript · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/jaisurya-dev-art/rigby2d) · [官网](https://rigby2d.com) · 个人维护 · 中文 README

**给游戏与影视作者的 2D 骨骼动画编辑器，支持 AI 辅助**

面向美术师的开源 2D 骨骼动画编辑器：从分层 PSD/SVG/Aseprite 一步生成骨骼、网格与 IK 绑定，提供图编辑器、物理与路径约束、口型同步、影片工作区渲染，导出 skeleton JSON/.skel 供 9 个运行时（Godot/Unity/Defold/Cocos 等）播放。AI 为可选路径：通过独立 MCP 服务器接入用户自选助手操作项目文件；无 AI 时全部功能可手动离线完成。另有本地 Whisper 转写与 MediaPipe 动作捕捉两个小型识别模型。提供浏览器版与 Windows/macOS/Linux 桌面包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- AutoRig：分层 PSD/SVG/Aseprite 一步生成骨骼、网格与 IK
- 9 个开源运行时逐帧对齐编辑器播放（JS/Rust/Godot/Unity/Cocos 等）
- 可选独立 MCP 服务器接入自选 AI 助手，无 AI 不影响任何功能
- 本地 Whisper 口型转写与 MediaPipe 视频动作捕捉，音频不上传

## 适用场景

- 给游戏角色做骨骼动画并导出到 Godot/Unity 等引擎
- 用影片工作区渲染带口型同步与镜头的动画短片
- 让 AI 助手通过 MCP 代做绑定与重复性动画工作
- 通过 CLI 与 Python 脚本在 CI 中自动导出与渲染

## 场景标签

 · 领域:游戏/影视动画工具

## 证据(README 行号)

> L5:  Open-source 2D skeletal animation for games and film.
> L104:  separate **MCP server** opens the same project files to an AI assistant you choose, if you want one
> L128: Use one, the other or a mix of both. If you never install the MCP server, no AI ever touches your

## 星数曲线

```mermaid
xychart-beta
    title "jaisurya-dev-art/rigby2d 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 312 --> 716
    line [345, 359, 387, 397, 403, 411, 419, 434, 438, 450, 460, 471, 483, 499, 511, 524, 531, 538, 558, 569, 605, 618, 625, 641, 653, 664, 683]
```

2026-11-25 345 → 2026-12-24 683（+338）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `650c2fa26c7e` · [字段定义](../../DATASET.md)*
