# marmikshah/atelier

⭐ 116 · Rust · MIT · 推送 2026-12-25 · [GitHub](https://github.com/marmikshah/atelier) · [官网](https://marmikshah.github.io/atelier/) · 个人维护

**给游戏开发者与 AI agent 的离线像素画编辑器与动画工具**

Atelier 是一款可从终端或编码 agent 操作的像素画编辑器：用纯文本 recipe 描述绘制过程，可提交到 Git 并离线逐层重放；支持图层与帧动画、调色板替换、导出 GIF 与 aseprite 格式，并为 Godot、Unity、Bevy 打包 texture atlas、生成 Tiled 地图。通过 CLI 与 MCP server 接入编辑器内的 agent，实现 agent 驱动的绘制与预览（--watch）。提供 macOS/Linux（Intel/ARM64）与 Windows 安装脚本，也支持 Docker、浏览器版与源码构建；README 注明代码由 AI 在人类指导下编写，未经逐行人审。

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

- 纯文本 recipe 提交 Git 并离线重放的绘制工作流
- CLI 与 MCP server 接入编码 agent 进行绘制
- 导出 aseprite 格式并打包 Godot/Unity/Bevy 的 texture atlas
- 提供浏览器 Remix 与内置 demo（atelier demo train）

## 适用场景

- 为游戏项目绘制与动画化 sprite 并打包 texture atlas
- 让编码 agent 通过 MCP 修改像素画场景
- 用文本 recipe 在 Git 中追踪和重放美术改动

## 场景标签

 · 领域:游戏开发/美术工具

## 证据(README 行号)

> L1: Atelier
> L56: - **Pair with an agent.** Connect your editor over MCP and run `atelier preview train --watch`. Ask the agent to tu
> L60: Atelier’s code was written by AI under human direction and hasn’t had line-by-line human review. Work on copies of 

## 星数曲线

```mermaid
xychart-beta
    title "marmikshah/atelier 星数(近 15 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 44 --> 122
    line [50, 51, 52, 53, 88, 106, 107, 109, 110, 111, 112, 114, 115, 116, 116]
```

2026-12-04 50 → 2026-12-26 116（+66）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `70d5073573fe` · [字段定义](../../DATASET.md)*
