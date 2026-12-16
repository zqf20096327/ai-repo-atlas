# ahujasid/mcp-for-blender

⭐ 39,139 · Python · GPL-3.0 · 推送 2026-12-15 · [GitHub](https://github.com/ahujasid/mcp-for-blender) · [官网](https://www.mcp-for-blender.com/) · 个人维护

**用任意 LLM 通过 MCP 控制 Blender 进行 3D 建模与场景操作**

由 Blender 插件与 MCP 服务器两部分组成：插件在 Blender 内启动 socket 服务器接收并执行命令，Python 服务器实现 Model Context Protocol 并连接二者。支持创建/修改/删除 3D 对象、材质控制、AI 直接编写 Blender Python、多视角渲染自检，以及接入 Poly Haven、Sketchfab、Meshy、Hunyuan3D、World Labs Atlas 等资产生成源。提供一键安装脚本配置常见 MCP 客户端，Docker 运行方式可用，另有 BLENDER_MCP_SAFE_MODE 脚本校验机制。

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

- Blender 插件（socket 服务器）+ MCP 服务器双组件架构
- 支持 Claude Desktop、Cursor、VS Code 等多种 MCP 客户端的一键配置
- 可视化自检：多角度、相机、线框、X 射线视图与渲染
- Safe mode 可在脚本执行前校验并阻断文件读写、联网等风险操作

## 适用场景

- 通过自然语言对话让 AI 在 Blender 中建模和搭建场景
- AI 生成并导入 3D 资产（Poly Haven、Sketchfab、Meshy 等）
- 把相机动画渲染成视频文件

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L1: MCP for Blender — Connect Blender to any LLM
> L142: 1. **Blender Addon** (`addon.py`) — a Blender addon that creates a socket server within Blender to receive and exe
> L143: 2. **MCP Server** (`src/blender_mcp/server.py`) — a Python server that implements the Model Context Protocol and c

## 星数曲线

```mermaid
xychart-beta
    title "ahujasid/mcp-for-blender 星数(近 26 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 34215 --> 39586
    line [34662, 34806, 34939, 35046, 35151, 35251, 35370, 35528, 35788, 35916, 36027, 36143, 36291, 36511, 36750, 36997, 37236, 37414, 37591, 37783, 38106, 38276, 38426, 38635, 38845, 39139]
```

2026-11-17 34,662 → 2026-12-16 39,139（+4,477）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `e78d56a22a7d` · [字段定义](../../DATASET.md)*
