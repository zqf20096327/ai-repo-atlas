# ahujasid/mcp-for-blender

⭐ 39,660 · Python · GPL-3.0 · 推送 2026-12-16 · [GitHub](https://github.com/ahujasid/mcp-for-blender) · [官网](https://www.mcp-for-blender.com/) · 个人维护

**通过 MCP 协议让 LLM 控制 Blender 进行 3D 建模**

由 Blender 插件（内建 socket 服务器）与实现 Model Context Protocol 的 Python 服务器组成的第三方集成，声明与 Blender 官方无关。AI 客户端经 MCP 向 Blender 发送命令，支持创建/修改/删除物体、材质控制、多角度渲染自检，AI 可直接编写 Blender Python 代码；可调用 Poly Haven、Sketchfab 等资产及 Meshy/Tripo 等生成服务。提供一键安装脚本自动配置 Claude Desktop、Cursor 等客户端，含 safe mode 校验脚本。注意 socket 服务器无认证加密。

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

- 双向通信：MCP 服务器经 socket 连接 Blender 插件执行命令
- 视觉自检：多角度、线框、X-ray、渲染图供 AI 检查自身工作
- 一键安装脚本自动发现并配置多个 MCP 客户端并装插件
- safe mode 可在脚本执行前校验并阻止风险代码

## 适用场景

- 用自然语言驱动 Blender 建模与场景搭建
- 让 AI 生成并检查自己的 Blender Python 脚本
- 在 Blender 内调用 AI 生成 3D 模型、图片与视频

## 场景标签

`AI 助手` `编码 Agent` `图像生成` · 领域:编码与开发

## 证据(README 行号)

> L6: Prompt-assisted 3D modeling, scene creation, and manipulation, driven by AI.
> L142: 1. **Blender Addon** (`addon.py`) — a Blender addon that creates a socket server within Blender to receive and exe
> L143: 2. **MCP Server** (`src/blender_mcp/server.py`) — a Python server that implements the Model Context Protocol and c

## 星数曲线

```mermaid
xychart-beta
    title "ahujasid/mcp-for-blender 星数(近 26 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 34355 --> 39767
    line [34806, 34939, 35046, 35151, 35251, 35370, 35528, 35788, 35916, 36027, 36143, 36291, 36511, 36750, 36997, 37236, 37414, 37591, 37783, 38106, 38276, 38426, 38635, 38845, 39139, 39316]
```

2026-11-18 34,806 → 2026-12-17 39,316（+4,510）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `f9aa6e574ff6` · [字段定义](../../DATASET.md)*
