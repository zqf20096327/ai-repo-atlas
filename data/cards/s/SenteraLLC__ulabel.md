# SenteraLLC/ulabel

⭐ 27 · JavaScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/SenteraLLC/ulabel) · 组织维护

**给计算机视觉从业者的浏览器端图像标注工具**

ULabel 是一个纯前端（frontend）的图像标注工具，通过 unpkg CDN script 标签、npm 包安装或 JavaScript import 三种方式嵌入任意 HTML 页面使用。README 提供创建标注会话（annotation session）的 API 说明与示例代码，并给出 React 项目集成的示例仓库（ulabel-react-demo）。开发侧使用 npm/nodejs，由 demo.js 启动静态服务器，用 npm run build 构建 dist 产物，ESLint 与 husky 负责格式检查与 git hooks。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 纯前端工具，可嵌入任意 HTML 页面
- 提供 unpkg CDN、npm 安装与 ES import 三种引入方式
- 提供 React 项目集成示例（ulabel-react-demo）
- 自带 demo 静态服务器与构建流程（npm run build）

## 适用场景

- 在网页中嵌入图像标注功能
- 为医学图像或目标检测数据集做标注
- 在 React 项目中集成标注组件

## 场景标签

 · 领域:计算机视觉/数据标注工具

## 证据(README 行号)

> L3: A browser-based tool for annotating images.
> L11: ULabel is an entirely "frontend" tool. It can be incorporated into any HTML page using either the unpkg cdn

## 星数曲线

```mermaid
xychart-beta
    title "SenteraLLC/ulabel 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 26 --> 28
    line [27, 27]
```

2026-11-26 27 → 2026-12-25 27（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `15f25f4fa232` · [字段定义](../../DATASET.md)*
