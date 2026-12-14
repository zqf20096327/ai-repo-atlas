# b-editor/beutl

⭐ 1,256 · C# · MIT · 推送 2026-12-14 · [GitHub](https://github.com/b-editor/beutl) · [官网](https://beutl.beditor.net) · 组织维护

**人机共用时间轴的开源动态图形与视频合成软件**

Beutl 是面向 Windows/macOS/Linux 的开源视频编辑与合成软件，以时间轴分层编辑为核心，配合节点图、关键帧与缓动曲线、SKSL/GLSL 着色器与 C# 脚本、音频效果与可视化器、Vulkan GPU 渲染与 MP4/MOV/MKV/WebM 导出。AI 方面：内置 Agent 标签页可让 AI agent 在当前项目中构建剪辑，产物以普通图层、关键帧和效果落在时间轴上，与人工编辑共享撤销历史；也可通过 MCP server 将 beutl-agent 注册到外部客户端，并通过 Skills 提供捆绑技能。支持扩展商店与基于 Git 的项目版本控制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI agent 与人工编辑共用同一时间轴与撤销历史
- 通过 MCP server 与外部 AI 客户端集成，提供捆绑 Skills
- 节点图、关键帧/缓动、SKSL/GLSL 着色器与 C# 脚本
- Vulkan GPU 渲染（macOS 经 MoltenVK，无 GPU 时软件回退）

## 适用场景

- 制作动态图形和文字动画视频
- 让 AI agent 搭好剪辑骨架后人工继续精修
- 通过扩展商店添加效果、编解码器和 UI
- 用 Git 跟踪剪辑历史并创建实验分支

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L10: Beutl (pronounced /bjútəl/) is free and open source video editing and compositing software for **Windows, macOS, an
> L62: An AI agent can build an edit in the project you have open while you watch. Everything it makes lands on the timeli
> L68: To use an agent outside the Agent tab, select your client in **Settings → AI Agents**, enable **MCP server**, and c

## 星数曲线

```mermaid
xychart-beta
    title "b-editor/beutl 星数(近 4 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14"]
    y-axis "stars" 1253 --> 1257
    line [1254, 1255, 1256, 1256]
```

2026-12-10 1,254 → 2026-12-14 1,256（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `696b5f5b4ac4` · [字段定义](../../DATASET.md)*
