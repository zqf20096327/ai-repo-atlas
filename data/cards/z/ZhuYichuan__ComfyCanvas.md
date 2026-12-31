# ZhuYichuan/ComfyCanvas

⭐ 80 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/ZhuYichuan/ComfyCanvas) · [官网](https://zhuyichuan.github.io/ComfyCanvas/) · 个人维护 · 中文 README

**ComfyUI 的纯前端无限画布 AI 创作工作台**

基于 basketikun/infinite-canvas fork 的 ComfyUI 专用分支，浏览器前端通过 REST/WebSocket 直连本地或云端 ComfyUI 端点，移除外部商用大模型 API。画布节点参数由绑定工作流槽位动态驱动，内置文生图、图生图、局部重绘、全能参考视频、首尾帧等工作流，并支持上传自定义工作流。还提供本地 Canvas Agent（经 MCP 连接 Codex/Claude Code 操作画布）、URL 动态安装的插件系统与提示词库。支持 git clone 源码和 docker compose 部署，数据保存在浏览器本地。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 纯前端架构直连 ComfyUI REST/WebSocket 端点，数据存浏览器本地
- 工作流槽位动态驱动画布节点参数控件（_meta.title）
- Canvas Agent 通过 MCP 连接 Codex/Claude Code 操作画布
- 内置文生图/图生图/局部重绘/全能参考视频/首尾帧等工作流

## 适用场景

- 在无限画布上连续探索与迭代 AI 生图和视频方案
- 不装本地显卡环境，用 LightCC/AutoDL 云端镜像直接开机生图
- 让 Agent 通过 MCP 代替人工操作画布节点
- 用 TypeScript SDK 开发画布节点插件

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L31: - **仅支持 ComfyUI**：生成渠道已全面收敛为本地自建 ComfyUI（默认 `http://127.0.0.1:8188`），浏览器前端直连 ComfyUI 官方 REST / WebSocket 端点，已移除 Ope
> L35: ComfyUI 无限画布（ComfyCanvas）是一款面向 AI 创作的开源可视化工作台：画布编排、AI 生图 / 视频生成、参考图编辑、Agent 智能助手、提示词库与素材管理都集中在同一个界面里，适合连续探索与迭代视觉方案。

## 星数曲线

```mermaid
xychart-beta
    title "ZhuYichuan/ComfyCanvas 星数(近 4 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-27", "2026-12-31"]
    y-axis "stars" 77 --> 81
    line [78, 79, 80, 80]
```

2026-12-24 78 → 2026-12-31 80（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `26e66e0c0332` · [字段定义](../../DATASET.md)*
