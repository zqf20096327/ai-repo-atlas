# caviarz/pictorium

⭐ 3 · JavaScript · MIT · 推送 2026-11-10 · [GitHub](https://github.com/caviarz/pictorium) · [官网](https://github.com/caviarz/pictorium#readme) · 个人维护 · 中文 README

**自托管 AI 图像生成工作台：无限画布上管理 GPT-Image 生成结果**

基于 Node.js 的自托管图像生成工作台，通过任意 OpenAI 兼容端点（自带 Base URL、API key、auth style 等配置）生成图像，结果组织在可平移缩放的无限画布上。支持文生图、图生图（参考图路由到 /images/edits，含多形态回退链）、批量生成与动画 GIF（字节级检测、无损存储）。数据全部存于浏览器 IndexedDB 与 localStorage，本地 server.js 代理请求解决 CORS。仅依赖 Node.js 18+，无 npm install 即可运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 接入任意 OpenAI 兼容端点：Base URL、API key、auth style、模型名均在 UI 配置，含 OpenAI/通用/本地 Ollama 三个预设
- 无限画布：平移、缩放、框选、多选、尺寸调整，内容持久化
- 动画 GIF 字节级检测与无损全流程保存（检测/规范化/存储/展示/下载）
- 零运行时依赖：仅 Node.js 18+ 与浏览器，无安装与构建步骤

## 适用场景

- 用自选的 OpenAI 兼容服务在本地画布上批量生成与整理图像
- 为图像生成任务附加参考图做编辑（image-to-image）
- 生成并保存动画 GIF 且保持完整帧数据
- 在本地保存全部生成数据，除所配置 provider 外不上传任何内容

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L3: **GPT-Image on an infinite canvas** — a self-hosted AI image generation workbench.
> L20: - **Bring your own provider** — any OpenAI-compatible endpoint (GPT-Image, Flux gateways, local

## 星数曲线

```mermaid
xychart-beta
    title "caviarz/pictorium 星数(近 2 点)"
    x-axis ["2026-12-04", "2026-12-10"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-04 3 → 2026-12-10 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `da5c69fca369` · [字段定义](../../DATASET.md)*
