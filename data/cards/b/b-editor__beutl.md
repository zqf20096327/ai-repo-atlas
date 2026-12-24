# b-editor/beutl

⭐ 1,264 · C# · MIT · 推送 2026-12-23 · [GitHub](https://github.com/b-editor/beutl) · [官网](https://beutl.beditor.net) · 个人维护

**人机共用同一时间线的开源视频合成软件**

面向 Windows/macOS/Linux 的免费开源视频编辑与合成软件，提供分层时间线、节点图、关键帧缓动、效果/着色器/脚本、音频混合与可视化器、GPU 渲染与多格式导出。其 AI 机制：AI agent 在打开的项目中直接在时间线上生成普通图层、关键帧与效果，与人共享同一撤销历史；通过设置启用 MCP server 并注册 beutl-agent 后，支持 MCP 的客户端可发现内置 skills。支持扩展商店与 Git 版本控制。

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

- AI agent 与人共用同一时间线与撤销历史，产物为普通图层/关键帧/效果
- MCP server 集成，支持 Skills 的客户端可发现内置技能
- Vulkan GPU 渲染（macOS 走 MoltenVK，无 GPU 有软件回退），导出 MP4/MOV/MKV/WebM
- 节点图过程化构图与 SKSL/GLSL 着色器、C# 脚本自定义效果

## 适用场景

- 让 AI agent 搭建剪辑草稿后人工继续精修
- 用节点图与关键帧制作动态图形动画
- 通过扩展商店增补效果、编解码器与界面功能

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L10: Beutl (pronounced /bjútəl/) is free and open source video editing and compositing software for **Windows, macOS, an
> L62: An AI agent can build an edit in the project you have open while you watch. Everything it makes lands on the timeli
> L68: To use an agent outside the Agent tab, select your client in **Settings → AI Agents**, enable **MCP server**, and c

## 星数曲线

```mermaid
xychart-beta
    title "b-editor/beutl 星数(近 8 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-20", "2026-12-22", "2026-12-24"]
    y-axis "stars" 1253 --> 1265
    line [1254, 1255, 1256, 1257, 1258, 1259, 1260, 1264]
```

2026-12-10 1,254 → 2026-12-24 1,264（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `23015eb64ad8` · [字段定义](../../DATASET.md)*
