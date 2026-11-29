# ahujasid/mcp-for-blender

⭐ 36,143 · Python · MIT · 推送 2026-11-28 · [GitHub](https://github.com/ahujasid/mcp-for-blender) · [官网](https://www.mcp-for-blender.com/) · 个人维护

**MCP 服务器与 Blender 插件：让 LLM 通过对话操控 Blender 建模**

由两部分组成：Blender 插件在 Blender 内启动 socket 服务器接收并执行命令，MCP 服务器实现 Model Context Protocol 并连接到该插件，从而让 Claude Desktop、Claude Code、Cursor、VS Code、Codex 等 MCP 客户端通过对话对 Blender 进行 3D 建模、场景创建与操作。支持对象增删改、材质控制、多角度视觉自检、AI 直接编写 Blender Python，并接入 Poly Haven、Sketchfab、Meshy、Tripo、Hyper3D Rodin、Hunyuan3D、World Labs 等资产与模型生成源。提供一行安装脚本、手动配置、pipx/Docker 等多种安装路径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 11.7 天,年发版 0,43 位贡献者
- 涨星:近 1 天 **+346**(自 20261016 起算)
- 安装:github 包 `release-assets` 月下载无数据
- 平台:WINDOWS / MACOS / LINUX · 协议:MCP

## 能力要点

- 双向通信：socket 服务器连接 LLM 客户端与 Blender
- 多角度/相机/线框/X 射线视图与渲染供 AI 自检成果
- 接入 Poly Haven、Sketchfab、Poly Pizza 及 Meshy/Tripo/Hyper3D Rodin/Hunyuan3D/World Labs 生成模型
- Safe mode 可在脚本执行前校验并拦截文件读写、联网等高风险操作

## 适用场景

- 用自然语言让 AI 帮我搭 3D 场景和做建模操作
- 在 Blender 里自动调整材质与颜色
- 让 AI 通过 Poly Haven/Sketchfab 素材和生成式模型快速填充场景

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L126: |**Two-way communication**|Connect Claude AI to Blender through a socket-based server|
> L141: 1. **Blender Addon** (`addon.py`) — a Blender addon that creates a socket server within Blender to receive and exe
> L142: 2. **MCP Server** (`src/blender_mcp/server.py`) — a Python server that implements the Model Context Protocol and c

## 星数曲线

```mermaid
xychart-beta
    title "ahujasid/mcp-for-blender 星数(近 27 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29"]
    y-axis "stars" 31830 --> 36535
    line [32416, 32501, 32602, 32707, 32815, 32903, 32987, 32222, 33651, 33894, 34033, 34189, 34307, 34429, 34520, 34662, 34806, 34939, 35046, 35151, 35251, 35370, 35528, 35788, 35916, 36027, 36143]
```

2026-10-27 32,416 → 2026-11-29 36,143（+3,727）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `90fd187a9d8f` · [字段定义](../../DATASET.md)*
