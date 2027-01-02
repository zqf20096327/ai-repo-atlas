# sideshowroberto/vfx-agent-toolkit

⭐ 29 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/sideshowroberto/vfx-agent-toolkit) · 个人维护

**给 VFX 制作人员的 Claude Code 插件与 MCP 连接器合集**

面向 VFX 制作流程的开源工具包：plugins 目录以 Claude Code 插件形式提供 70+ 个技能与专用 agent，覆盖 Nuke 合成、Houdini 程序化、Unreal、Blender、ComfyUI、Maya 等制作知识；connectors 目录通过 MCP 将 Claude Code 接入正在运行的应用，使 agent 可创建 Nuke 节点、驱动 Houdini、控制 Unreal、调用 Magnific/Seedance 生成。安装走 Claude Code 的 marketplace 命令与 PowerShell 脚本，安装器为 Windows 优先；技能/agent 为纯 markdown，可在任意支持 Claude Code 的平台使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 70+ 技能插件覆盖 Nuke/Houdini/Unreal/Blender/ComfyUI/Maya 等制作环节
- MCP 连接器把 Claude Code 接入运行中的应用，跨多应用协同执行单条指令
- 声明 VFX 制作经验的技能集合（每个技能有实际项目产出）
- MIT 许可，README 附第三方 MCP 服务器的归属与许可说明

## 适用场景

- 在 Claude Code 中让 agent 跨 Blender/Houdini 与 Nuke 完成 3D 制作与合成
- 通过 ComfyUI/Magnific/Seedance 连接器做图像与视频生成批次
- 为 Nuke/Houdini/Unreal 等配置 MCP 连接，用自然语言驱动制作软件

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L18: - **Plugins** (`plugins\`) teach Claude Code how to do VFX work. Each plugin is
> L21: - **Connectors** (`connectors\`) wire Claude Code to your running applications
> L119: Connectors register MCP servers that bridge Claude Code to your applications.

## 星数曲线

```mermaid
xychart-beta
    title "sideshowroberto/vfx-agent-toolkit 星数(近 8 点)"
    x-axis ["2026-12-03", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-23", "2026-12-25", "2026-12-31", "2027-01-02"]
    y-axis "stars" 20 --> 30
    line [21, 22, 23, 24, 26, 27, 29, 29]
```

2026-12-03 21 → 2027-01-02 29（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `e5c4d7a88f5f` · [字段定义](../../DATASET.md)*
