# ahujasid/mcp-for-blender

⭐ 43,066 · Python · GPL-3.0 · 推送 2026-12-29 · [GitHub](https://github.com/ahujasid/mcp-for-blender) · [官网](https://www.mcp-for-blender.com/) · 个人维护

**用任意 LLM 通过 MCP 控制 Blender 进行 3D 建模**

通过 MCP（Model Context Protocol）将 Blender 与 LLM 客户端连接的社区插件：Blender 插件内启动 socket 服务器，MCP 服务器对接 Claude Desktop、Cursor、Codex 等 AI 应用，使 AI 能创建/修改/删除 3D 对象、控制材质、执行 Blender Python 代码并进行多角度视觉自检。另可调用 Meshy、Tripo、Hyper3D Rodin、Hunyuan3D 等生成 3D 模型及图像/视频。提供 safe mode 校验脚本；socket 无鉴权，需保持 localhost。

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

- Socket 服务器实现 Blender 与 MCP 客户端双向通信
- AI 直接写并执行 Blender Python 代码，支持多角度渲染自检
- 集成 Poly Haven/Sketchfab/Poly Pizza 资产及 Meshy、Tripo、Hyper3D Rodin、Hunyuan3D、World Labs Atlas 生成
- Safe mode 校验脚本，阻止文件读写/网络访问等风险操作

## 适用场景

- 用自然语言让 AI 建模并创建 3D 场景
- AI 辅助修改材质、颜色与对象属性
- 通过多角度视图让 AI 检查自己的建模结果

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L1: MCP for Blender — Connect Blender to any LLM
> L6: Prompt-assisted 3D modeling, scene creation, and manipulation, driven by AI.
> L142: 1. **Blender Addon** (`addon.py`) — a Blender addon that creates a socket server within Blender to receive and exe

## 星数曲线

```mermaid
xychart-beta
    title "ahujasid/mcp-for-blender 星数(近 27 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 36409 --> 43471
    line [36997, 37236, 37414, 37591, 37783, 38106, 38276, 38426, 38635, 38845, 39139, 39316, 39660, 39886, 40064, 40275, 40524, 40734, 40951, 41157, 41355, 41556, 41877, 42414, 42673, 42883, 42883]
```

2026-12-04 36,997 → 2027-01-02 42,883（+5,886）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `a0c35c223ca2` · [字段定义](../../DATASET.md)*
