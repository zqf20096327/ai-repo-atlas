# ahujasid/mcp-for-blender

⭐ 37,591 · Python · GPL-3.0 · 推送 2026-12-04 · [GitHub](https://github.com/ahujasid/mcp-for-blender) · [官网](https://www.mcp-for-blender.com/) · 个人维护

**让任意 LLM 通过 MCP 控制 Blender 建模的插件**

由 Blender 插件（内置 socket 服务器接收并执行命令）与实现 Model Context Protocol 的 Python MCP 服务器两部分组成，使 Claude Desktop、Cursor、Codex 等 MCP 客户端能对 Blender 执行对象增删改、材质调整、Python 代码执行等操作。提供一键安装脚本自动配置客户端与插件，支持 Docker 运行 MCP 服务器、可选安全模式校验 AI 生成的脚本，另含 Meshy/Tripo 等 AI 3D 模型生成接入。需要本机安装 Blender 3.0+ 与 uv。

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

- Blender 插件 + MCP 服务器双组件架构，socket 双向通信
- 一键安装脚本自动发现并配置多个 MCP 客户端
- 多角度截图/线框等视觉验证，供 AI 自检结果
- 可选安全模式：运行前校验脚本并拦截高风险代码

## 适用场景

- 用自然语言让 AI 在 Blender 中建模和搭场景
- 给 MCP 客户端添加操控 Blender 的工具集
- 在 Blender 内调用第三方服务生成 3D 模型/图片/视频

## 场景标签

 · 领域:3D 创作/LLM 工具集成

## 证据(README 行号)

> L1: MCP for Blender — Connect Blender to any LLM
> L142: 1. **Blender Addon** (`addon.py`) — a Blender addon that creates a socket server within Blender to receive and exe
> L143: 2. **MCP Server** (`src/blender_mcp/server.py`) — a Python server that implements the Model Context Protocol and c

## 星数曲线

```mermaid
xychart-beta
    title "ahujasid/mcp-for-blender 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 33257 --> 37985
    line [33651, 33894, 34033, 34189, 34307, 34429, 34520, 34662, 34806, 34939, 35046, 35151, 35251, 35370, 35528, 35788, 35916, 36027, 36143, 36291, 36511, 36750, 36997, 37236, 37414, 37591, 37591]
```

2026-11-08 33,651 → 2026-12-08 37,591（+3,940）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `739c51143c66` · [字段定义](../../DATASET.md)*
