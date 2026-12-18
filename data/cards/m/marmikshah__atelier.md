# marmikshah/atelier

⭐ 111 · Rust · MIT · 推送 2026-12-17 · [GitHub](https://github.com/marmikshah/atelier) · [官网](https://marmikshah.github.io/atelier/) · 个人维护

**供终端与编码 Agent 使用的像素画与动画制作工具**

Atelier 是一个以命令行为主的像素画与动画工作室：通过纯文本 recipe 描述精灵图与多图层多帧动画，提交到 Git 后可离线逐层重放构建；支持导出 GIF 与 aseprite 分层文件，浏览器端提供 Remix 示例（改调色板、隐藏图层、调节时序）。安装脚本会自动连接检测到的编码 Agent，也可通过 MCP 接入编辑器让 Agent 修改画面，并支持监听文件变化、生成调色板变体与纹理图集打包。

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

- 纯文本 recipe 提交 Git，可离线逐层重放构建
- 通过 MCP 连接编码 Agent，由 Agent 修改画面
- 导出 GIF 与可编辑的 aseprite 分层文件
- 监听文件变化、生成调色板变体、打包纹理图集

## 适用场景

- 在终端或让编码 Agent 代为生成与修改像素精灵图
- 为游戏项目制作调色板变体并打包纹理图集
- 将 GIF 与 recipe 分享给他人进行 Remix

## 场景标签

`图像生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L40: The installer checks the archive, updates your PATH and connects detected agents. Set `ATELIER_NO_MODIFY_PATH=1` or
> L56: - **Pair with an agent.** Connect your editor over MCP and run `atelier preview train --watch`. Ask the agent to tu

## 星数曲线

```mermaid
xychart-beta
    title "marmikshah/atelier 星数(近 10 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-18"]
    y-axis "stars" 44 --> 117
    line [50, 51, 52, 53, 88, 106, 107, 109, 110, 111]
```

2026-12-04 50 → 2026-12-18 111（+61）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `4e7f6d7cd7e4` · [字段定义](../../DATASET.md)*
