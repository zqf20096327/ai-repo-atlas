# Mooshieblob1/MooshieUI

⭐ 239 · TypeScript · AGPL-3.0 · 推送 2026-12-11 · [GitHub](https://github.com/Mooshieblob1/MooshieUI) · [官网](https://mooshieui.com) · 个人维护

**面向新手的 ComfyUI 图形界面：生成图像/视频/音乐/3D**

基于 Svelte 5 与 Rust（Tauri）构建的 ComfyUI 前端，将节点图操作封装为引导式工作流，覆盖文生图、图像编辑、局部重绘、视频生成、音乐工作室与图生 3D（实验性）。以桌面应用（Windows/Linux/Apple Silicon macOS）或浏览器/服务器模式运行，支持 Docker 自托管、多用户与移动端界面。另支持通过用户自有 NovelAI API key 生成图像，并可经 MCP 服务器让 Claude、Cursor 等助手调用生成功能。视频、音乐与 Anime Scenes 等功能依赖对应模型与云服务 key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 桌面安装包与 Docker 两种运行方式，内置安装向导自动配置 uv/Python/ComfyUI/PyTorch
- 支持图像、视频、音乐、图生 3D 四类生成，内置画布遮罩编辑器与队列管理
- 智能模型识别覆盖 30+ 模型家族（哈希/元数据/张量结构/文件名）
- 可选 MCP 服务器供 Claude Code、Cursor 等助手调用生成、队列与图库检索

## 适用场景

- 不用手写节点图就能用 ComfyUI 生成图片和视频
- 在局域网或 Docker 上自托管多用户生成服务
- 用自己的 NovelAI 订阅生成图像并预估 Anlas 消耗
- 让桌面 AI 助手通过 MCP 代为生成图片和搜索图库

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L3: MooshieUI is a beginner-friendly interface for image, video, music and 3D generation through ComfyUI, with optional 
> L8: Built with **Svelte 5** + **Rust**, it hides ComfyUI's node-graph complexity behind a clean, guided workflow so you 

## 星数曲线

```mermaid
xychart-beta
    title "Mooshieblob1/MooshieUI 星数(近 15 点)"
    x-axis ["2026-11-13", "2026-11-15", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 223 --> 240
    line [224, 225, 228, 230, 231, 232, 233, 234, 235, 236, 238, 237, 238, 239, 239]
```

2026-11-13 224 → 2026-12-12 239（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `6d81426d44fe` · [字段定义](../../DATASET.md)*
