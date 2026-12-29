# b-editor/beutl

⭐ 1,267 · C# · MIT · 推送 2026-12-27 · [GitHub](https://github.com/b-editor/beutl) · [官网](https://beutl.beditor.net) · 个人维护

**人类与 AI agent 共同编辑同一时间线的视频合成软件**

开源的动态图形与视频合成软件，支持 Windows/macOS/Linux：分层时间线、节点图、关键帧缓动、SKSL/GLSL 着色器与 C# 脚本、音频混音与可视化器、文字排版、3D 场景。AI 部分：AI agent 可在已打开的项目中构建剪辑，产物落为普通图层、关键帧与效果，与人工编辑共享同一撤销历史；通过 MCP 注册 `beutl-agent` 到外部客户端，支持 Skills 发现。还提供扩展商店与基于 Git 的版本控制，导出支持 MP4/MOV/MKV/WebM。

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

- AI agent 与人工编辑共享同一时间线与撤销历史
- 节点图程序化视觉与关键帧缓动（Back/Bounce/Elastic/样条曲线）
- Vulkan GPU 渲染（macOS 经 MoltenVK，含软件回退）与超采样导出
- 通过 MCP Skills 连接外部 agent 客户端，注册 beutl-agent

## 适用场景

- 制作动态图形动画并用关键帧精细调整
- 让 AI agent 先搭出剪辑骨架，再人工接手细化
- 通过节点图与着色器构建程序化视觉效果
- 用 Git 追踪项目编辑历史并回滚到早期版本

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L10: Beutl (pronounced /bjútəl/) is free and open source video editing and compositing software for **Windows, macOS, an
> L62: An AI agent can build an edit in the project you have open while you watch. Everything it makes lands on the timeli
> L68: To use an agent outside the Agent tab, choose **Install** beside your client in **Settings → AI Agents → External a

## 星数曲线

```mermaid
xychart-beta
    title "b-editor/beutl 星数(近 11 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-20", "2026-12-22", "2026-12-24", "2026-12-26", "2026-12-28", "2026-12-29"]
    y-axis "stars" 1253 --> 1268
    line [1254, 1255, 1256, 1257, 1258, 1259, 1260, 1264, 1265, 1267, 1267]
```

2026-12-10 1,254 → 2026-12-29 1,267（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `b8edcd32e0b7` · [字段定义](../../DATASET.md)*
