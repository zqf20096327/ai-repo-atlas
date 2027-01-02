# marmikshah/atelier

⭐ 120 · Rust · MIT · 推送 2026-12-25 · [GitHub](https://github.com/marmikshah/atelier) · [官网](https://marmikshah.github.io/atelier/) · 个人维护

**供游戏开发者与编码代理使用的离线像素画编辑器**

基于 Rust CLI 的像素画绘制与动画工具：在终端或经 MCP 接入的编码代理中绘制精灵与动画场景，动画以纯文本 recipe 提交到 Git 并可离线逐层回放；支持导出 GIF 与 aseprite 格式、打包纹理图集、生成 Tiled 地图，面向 Godot、Unity、Bevy 等引擎工作流。提供浏览器版 Remix 与 VS Code 实时预览扩展。README 注明代码由 AI 在人类指导下编写、未经逐行人工审查。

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

- 纯文本 recipe 提交 Git，离线逐层回放动画
- MCP 服务器接入编码代理，用自然语言修改精灵
- 导出 aseprite 格式、打包纹理图集、生成 Tiled 地图
- 提供安装包与浏览器 Remix，无需账号与联网

## 适用场景

- 为 Godot/Unity/Bevy 游戏制作精灵动画与纹理图集
- 让编码代理通过 MCP 修改像素画并实时预览
- 用纯文本 recipe 版本化管理像素美术资产

## 场景标签

 · 领域:游戏开发/创作工具

## 证据(README 行号)

> L4:  Draw sprites and animated scenes from your terminal or with a coding agent.
> L56: - **Pair with an agent.** Connect your editor over MCP and run `atelier preview train --watch`. Ask the agent to tu
> L58: - **Build for a game.** Use Atelier 0.6.0 to check builds, assemble characters, pack texture atlases and generate T

## 星数曲线

```mermaid
xychart-beta
    title "marmikshah/atelier 星数(近 19 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 43 --> 127
    line [50, 51, 52, 53, 88, 106, 107, 109, 110, 111, 112, 114, 115, 116, 117, 118, 119, 120, 120]
```

2026-12-04 50 → 2027-01-02 120（+70）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `0a8b1221e51e` · [字段定义](../../DATASET.md)*
