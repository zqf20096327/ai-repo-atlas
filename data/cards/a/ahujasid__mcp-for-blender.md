# ahujasid/mcp-for-blender

⭐ 38,106 · Python · GPL-3.0 · 推送 2026-12-08 · [GitHub](https://github.com/ahujasid/mcp-for-blender) · [官网](https://www.mcp-for-blender.com/) · 个人维护

**让任意 LLM 客户端通过 MCP 控制 Blender 进行 3D 建模**

由 Blender 插件（内置 socket 服务器）与实现 Model Context Protocol 的 Python 服务器组成的集成工具，向 Claude Desktop、Claude Code、Cursor、VS Code 等 MCP 客户端暴露 Blender 操作能力：创建/修改/删除对象、材质控制、执行 Blender Python 代码、多角度截图供 AI 自检，并接入 Poly Haven/Sketchfab 资产与 Meshy、Tripo 等生成服务。一行脚本自动配置客户端与插件；socket 服务无认证加密，README 建议保持 localhost 并提供 safe mode 脚本校验。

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

- 通过 socket 服务器实现 LLM 与 Blender 双向通信，AI 可直接执行 Blender Python
- 多角度/线框/X-ray 视图与渲染截图供 AI 视觉自检
- 接入 Poly Haven、Sketchfab、Poly Pizza 资产及 Meshy/Tripo/Hyper3D Rodin/Hunyuan3D/World Labs 生成服务
- 提供一键安装脚本与 safe mode 脚本校验机制

## 适用场景

- 用自然语言让 AI 在 Blender 里建模、搭场景、调材质
- 让 AI 生成 3D 资产并导入 Blender 场景
- 把 Blender 相机动画转成视频

## 场景标签

 · 领域:3D 创作/开发工具集成

## 证据(README 行号)

> L1: MCP for Blender — Connect Blender to any LLM
> L143: 2. **MCP Server** (`src/blender_mcp/server.py`) — a Python server that implements the Model Context Protocol and c
> L60: It installs uv if needed, finds the MCP clients on your machine (Claude Desktop, Claude Code, Codex, Cursor, VS Cod

## 星数曲线

```mermaid
xychart-beta
    title "ahujasid/mcp-for-blender 星数(近 26 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 33798 --> 38497
    line [34189, 34307, 34429, 34520, 34662, 34806, 34939, 35046, 35151, 35251, 35370, 35528, 35788, 35916, 36027, 36143, 36291, 36511, 36750, 36997, 37236, 37414, 37591, 37783, 38106, 38106]
```

2026-11-12 34,189 → 2026-12-11 38,106（+3,917）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `34e9bbf84961` · [字段定义](../../DATASET.md)*
