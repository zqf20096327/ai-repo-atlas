# YujxZJCN/HiDesign

⭐ 101 · TypeScript · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/YujxZJCN/HiDesign) · 个人维护 · 中文 README

**产品团队的协作原型工作区：从想法到可交互 HTML**

面向 PM、设计师与工程师的共享原型工作区：将需求提示转为产品简报与功能清单，在嵌入式 Excalidraw 画布上多人实时绘制流程图，再生成可交互 HTML 原型并支持画布上直接编辑 DOM、标注反馈与导出 React/Vite/HTML/PDF。内置 35 套品牌设计系统（URL 提取、令牌导入、远程订阅），提供版本树、视觉 diff、RBAC 与中英文 UI。用户自带 API key 或复用本机 codex/claude CLI，支持 Node.js 本地运行或 Docker 自托管（团队模式需 PostgreSQL 16 与 MinIO）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三阶段流程：产品简报→Excalidraw 多屏流程→交互式 HTML 原型
- 画布直接编辑渲染元素并回写 HTML 源码，支持撤销/重做
- 35 套内置设计系统，支持 URL 提取与 Figma Tokens/W3C 令牌导入
- WebSocket 实时协作（CvRDT + 三方合并）、4 级 RBAC 与版本视觉 diff

## 适用场景

- 产品团队在共享画布上对齐需求并绘制多屏流程
- 用自有模型 key 生成并迭代可交互 HTML 原型
- 把原型导出为 React 项目交付给工程团队
- 自托管部署供团队做带权限的多人评审

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L23: HiDesign brings PMs, designers, and engineers into one shared project: align on scope, sketch multi-screen flows, a
> L44: - **Try without an API key**: Click **Try 3-Stage Showcase (No Key)** on the home screen to load a complete interac
> L51: Turn a short prompt or pasted reference screenshot into an editable **Product Brief**, three **Product Direction** 

## 星数曲线

```mermaid
xychart-beta
    title "YujxZJCN/HiDesign 星数(近 8 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-18"]
    y-axis "stars" 20 --> 106
    line [27, 33, 34, 35, 36, 37, 65, 99]
```

2026-12-07 27 → 2026-12-18 99（+72）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `e25988ddc0c7` · [字段定义](../../DATASET.md)*
