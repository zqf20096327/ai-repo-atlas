# atharva9167j/preso

⭐ 23 · TypeScript · MIT · 推送 2026-11-29 · [GitHub](https://github.com/atharva9167j/preso) · [官网](https://preso-ai.vercel.app/) · 个人维护

**浏览器内 BYOK AI 幻灯片生成与编辑工具**

本地优先的演示文稿生成工具：从提示词、文本、文档或 PPTX 模板生成可编辑幻灯片，全部在浏览器中完成，数据存于 IndexedDB，无服务器存储与遥测。AI 调用采用 BYOK 模式，用户自备 Google Gemini API key 直连调用；支持绝对定位矢量画布编辑、动画/转场、导出 PPTX/PDF/HTML/图片及 .presotx 项目包。安装依赖 Node.js v18+ 与 pnpm/npm，以 Vite 开发服务器运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Prompt/Text/Doc/PPTX 模板四种来源生成幻灯片
- BYOK 直连 Google Gemini，key 存于本地 IndexedDB
- 基于 react-moveable 的绝对定位矢量画布与元素级 AI Remix
- 导出 PPTX、PDF、离线 HTML、图片与 .presotx 归档

## 适用场景

- 从一份文档或会议笔记快速生成幻灯片初稿
- 在浏览器中自由拖拽编辑幻灯片并导出 PPTX
- 不想让演示文稿数据离开本机的隐私敏感用户

## 场景标签

 · 领域:办公/演示文稿工具

## 证据(README 行号)

> L5:  Local-first, BYOK AI presentation architect with an absolute-positioned vector canvas.
> L7:  Transform prompts, raw notes, documents, and PPTX templates into editable, designer-grade slide decks — directly in
> L121:     B -->|Direct Browser Call| C[Google Gemini API - BYOK]

## 星数曲线

```mermaid
xychart-beta
    title "atharva9167j/preso 星数(近 4 点)"
    x-axis ["2026-11-24", "2026-12-09", "2026-12-12", "2026-12-23"]
    y-axis "stars" 20 --> 24
    line [21, 22, 23, 23]
```

2026-11-24 21 → 2026-12-23 23（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `9e50a0a27a37` · [字段定义](../../DATASET.md)*
