# jaisurya-dev-art/rigby2d

⭐ 605 · JavaScript · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/jaisurya-dev-art/rigby2d) · [官网](https://rigby2d.com) · 个人维护

**开源 2D 骨骼动画编辑器，服务游戏与影片制作**

面向艺术家与游戏/影片团队的 2D 骨骼动画编辑器：导入分层 PSD/SVG/Aseprite 后一键 AutoRig 生成骨骼、网格与 IK，提供完整绑定工具集、图编辑器、影片工作区（4K、时间码、镜头、音频轨、口型同步）与场景合成。支持 Python 脚本与 rigby 命令行自动化，导出 JSON/.skel 与精灵图集，由 9 个开源运行时在 Godot、Unity、Defold、Cocos、Phaser、PixiJS、Rust 等环境中逐帧回放。明确定位无生成式 AI，仅含可选的本地 Whisper 转写、MediaPipe 动捕与可选 MCP 服务器。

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

- AutoRig：分层 PSD/SVG/Aseprite 一步生成骨骼、网格与 IK
- 9 个开源运行时在 Godot/Unity/Defold/Cocos 等引擎逐帧回放
- 影片工作区：4K、时间码、音频轨与基于本地 Whisper 的口型同步
- 可选 MCP 服务器供 AI 助手读写项目文件，独立于编辑器

## 适用场景

- 为游戏角色制作骨骼动画并导出到引擎运行时
- 用影片工作区渲染带口型同步与特效的动画短片
- 通过命令行与 Python 脚本在 CI 中自动化导出与渲染
- 从 Spine/DragonBones 项目迁移到开源工具

## 场景标签

 · 领域:游戏/动画工具

## 证据(README 行号)

> L102:  separate **MCP server** opens the same project files to an AI assistant you choose, if you want one
> L126: |Needs AI for any feature|**No.** Every feature works fully offline, by hand.|
> L137: **Two optional helpers use small recognition models, on your computer.** They read what you give

## 星数曲线

```mermaid
xychart-beta
    title "jaisurya-dev-art/rigby2d 星数(近 26 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 269 --> 635
    line [299, 313, 321, 327, 337, 345, 359, 387, 397, 403, 411, 419, 434, 438, 450, 460, 471, 483, 499, 511, 524, 531, 538, 558, 569, 605]
```

2026-11-19 299 → 2026-12-18 605（+306）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `bcf2b5029c03` · [字段定义](../../DATASET.md)*
