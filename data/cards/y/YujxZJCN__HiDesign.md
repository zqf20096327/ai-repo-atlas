# YujxZJCN/HiDesign

⭐ 111 · TypeScript · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/YujxZJCN/HiDesign) · 个人维护 · 中文 README

**给产品团队用的 AI 原型工作台：从想法到可交互 HTML**

面向 PM、设计师与工程师的协作原型工作区，流程分三阶段：将提示或参考截图转为可编辑的产品简报与功能清单；在嵌入式 Excalidraw 画布上多人实时绘制多屏流程；在沙箱预览中生成并直接编辑 HTML 原型，支持 DOM 级直接修改、视觉标注与版本树/视觉 diff，可导出 React/Vite/Tailwind 项目、独立 HTML、TSX 或 PDF。内置 35 个品牌设计系统并支持从 URL 提取或导入 token。AI 部分使用用户自己的云 API key 或本机已登录的 codex/claude CLI（经本地 MCP 桥接），密钥以 AES-256-GCM 加密存储；无 key 时可加载完整示例项目。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Idea→Sketch→Prototype 三阶段工作流，生成产品简报、Excalidraw 线框与 HTML 原型
- DOM 直接编辑画布，改动写回 HTML 源码并支持撤销/重做
- 35 个内置品牌设计系统，支持 URL 提取、token 导入与远程订阅
- WebSocket/SSE 实时协作：CvRDT 画布同步、3-way 合并、4 级 RBAC 与版本 diff

## 适用场景

- 产品团队把粗略想法对齐成简报、线框并快速产出可交互原型
- 设计师用自带品牌 token 生成符合品牌规范的原型页面
- 多人实时评审原型、留评论标注并按版本分支对比视觉差异
- 自托管一个不依赖厂商积分、可接入自有模型 key 的原型工具

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L23: HiDesign brings PMs, designers, and engineers into one shared project: align on scope, sketch multi-screen flows, a
> L51: Turn a short prompt or pasted reference screenshot into an editable **Product Brief**, three **Product Direction** 
> L111: Use your own keys for **OpenRouter**, **Anthropic**, **OpenAI**, **Google AI Studio (Gemini)**, or **DeepSeek** (e

## 星数曲线

```mermaid
xychart-beta
    title "YujxZJCN/HiDesign 星数(近 15 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-30", "2026-12-31"]
    y-axis "stars" 19 --> 119
    line [27, 33, 34, 35, 36, 37, 65, 99, 101, 102, 103, 106, 108, 110, 111]
```

2026-12-07 27 → 2026-12-31 111（+84）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `0a38c20979fe` · [字段定义](../../DATASET.md)*
