# b-editor/beutl

⭐ 1,258 · C# · MIT · 推送 2026-12-16 · [GitHub](https://github.com/b-editor/beutl) · [官网](https://beutl.beditor.net) · 个人维护 · 中文 README

**人机共编辑同一时间线的开源视频合成软件**

面向 Windows/macOS/Linux 的免费开源视频编辑与合成软件，提供时间线分层、节点图、关键帧缓动、内置效果与 SKSL/GLSL 着色器、C# 脚本、音频混音与可视化器、Vulkan GPU 渲染导出等。AI 部分为可接管时间线的 Agent：其产出以普通图层/关键帧/效果落盘，与人工编辑共享撤销历史，并支持在设置中启用 MCP server 注册 beutl-agent 供外部客户端调用；另提供扩展商店与基于 Git 的项目版本管理。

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

- AI Agent 编辑以普通图层落盘，与人工编辑共享撤销历史
- 支持 MCP server 与 beutl-agent 注册，外部客户端可发现内置技能
- 节点图、关键帧缓动、着色器（SKSL/GLSL）与 C# 脚本扩展效果
- Vulkan GPU 渲染（macOS 用 MoltenVK，无 GPU 时软件回退）

## 适用场景

- 制作动态图形与文字动画并多格式导出
- 让 AI Agent 搭建剪辑初稿后人工继续打磨
- 通过扩展商店添加效果、编解码器与界面组件
- 用 Git 追踪剪辑历史并回滚实验性分支

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L10: Beutl (pronounced /bjútəl/) is free and open source video editing and compositing software for **Windows, macOS, an
> L62: An AI agent can build an edit in the project you have open while you watch. Everything it makes lands on the timeli
> L68: To use an agent outside the Agent tab, select your client in **Settings → AI Agents**, enable **MCP server**, and c

## 星数曲线

```mermaid
xychart-beta
    title "b-editor/beutl 星数(近 5 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17"]
    y-axis "stars" 1253 --> 1259
    line [1254, 1255, 1256, 1257, 1258]
```

2026-12-10 1,254 → 2026-12-17 1,258（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `cb1fa2ec3373` · [字段定义](../../DATASET.md)*
