# ahujasid/mcp-for-blender

⭐ 41,355 · Python · GPL-3.0 · 推送 2026-12-21 · [GitHub](https://github.com/ahujasid/mcp-for-blender) · [官网](https://www.mcp-for-blender.com/) · 个人维护

**用 MCP 把 Blender 3D 接入各类 LLM 客户端的插件**

由 Blender 插件与 MCP 服务器两部分组成：插件在 Blender 内启动 socket 服务器接收并执行命令，MCP 服务器实现 Model Context Protocol 并与插件通信，使 Claude Desktop、Claude Code、Cursor、VS Code 等 MCP 客户端能操作 Blender。支持对象创建/修改/删除、材质控制、多视角截图供 AI 自检、AI 直接编写 Blender Python 代码，以及调用 Poly Haven、Sketchfab、Meshy、Tripo、Hunyuan3D 等资产与生成服务。提供一键安装脚本、uvx/pipx/py 手动路径与 Docker 运行方式。声明为第三方集成，非 Blender 官方出品，采用 GPL v3 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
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

- 插件（Blender 内 socket 服务器）+ MCP 服务器双组件架构
- 对象操作、材质控制、多视角截图自检与 AI 直接编写 Blender Python
- 接入 Poly Haven/Sketchfab 资产及 Meshy、Tripo、Hyper3D Rodin、Hunyuan3D、World Labs Atlas 生成服务
- 一键安装脚本自动检测并配置多个 MCP 客户端，另支持 Docker 运行

## 适用场景

- 用自然语言在 Blender 中创建和修改 3D 场景
- 让 AI 通过截图检查并迭代自己的建模结果
- 在 Blender 中生成 AI 3D 模型与视频

## 场景标签

 · 领域:3D建模/AI 工具集成

## 证据(README 行号)

> L1: MCP for Blender — Connect Blender to any LLM
> L126: |**Two-way communication**|Connect Claude AI to Blender through a socket-based server|
> L143: 2. **MCP Server** (`src/blender_mcp/server.py`) — a Python server that implements the Model Context Protocol and c

## 星数曲线

```mermaid
xychart-beta
    title "ahujasid/mcp-for-blender 星数(近 27 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 35373 --> 41898
    line [35916, 36027, 36143, 36291, 36511, 36750, 36997, 37236, 37414, 37591, 37783, 38106, 38276, 38426, 38635, 38845, 39139, 39316, 39660, 39886, 40064, 40275, 40524, 40734, 40951, 41157, 41355]
```

2026-11-27 35,916 → 2026-12-26 41,355（+5,439）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `0fbe95340819` · [字段定义](../../DATASET.md)*
