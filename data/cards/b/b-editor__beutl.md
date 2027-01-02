# b-editor/beutl

⭐ 1,273 · C# · MIT · 推送 2027-01-01 · [GitHub](https://github.com/b-editor/beutl) · [官网](https://beutl.beditor.net) · 个人维护 · 中文 README

**人与 AI agent 共用一条时间线的视频合成软件**

开源（MIT）的动态图形与视频合成软件，覆盖 Windows/macOS/Linux。核心功能：分层时间线、节点图程序化视觉、关键帧与缓动曲线、SKSL/GLSL 着色器与 C# 脚本、音频混音与可视化器、GPU 渲染导出（MP4/MOV/MKV/WebM）、扩展商店与基于 Git 的版本控制。AI 部分：Agent 可在打开的项目中自动搭建剪辑，产出以普通图层/关键帧/特效落在时间线上，与人手编辑共享同一撤销历史；通过 MCP 注册 beutl-agent 供外部客户端调用。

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

- AI agent 与人共用同一时间线与撤销历史的协同剪辑
- 基于 MCP 的外部 agent 客户端接入（beutl-agent 注册）
- 节点图 + 关键帧 + SKSL/GLSL 着色器 + C# 脚本的自定义能力
- Vulkan GPU 渲染（macOS 走 MoltenVK）与扩展商店

## 适用场景

- 制作动态图形与排版动画
- 让 agent 搭建初剪后由人工继续精修
- 用节点图与着色器构建程序化视觉效果

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L10: Beutl (pronounced /bjútəl/) is free and open source video editing and compositing software for **Windows, macOS, an
> L62: An AI agent can build an edit in the project you have open while you watch. Everything it makes lands on the timeli
> L68: To use an agent outside the Agent tab, choose **Install** beside your client in **Settings → AI Agents → External a

## 星数曲线

```mermaid
xychart-beta
    title "b-editor/beutl 星数(近 13 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-20", "2026-12-22", "2026-12-24", "2026-12-26", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 1253 --> 1272
    line [1254, 1255, 1256, 1257, 1258, 1259, 1260, 1264, 1265, 1267, 1268, 1271, 1271]
```

2026-12-10 1,254 → 2027-01-02 1,271（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `4c0c2597ce7a` · [字段定义](../../DATASET.md)*
