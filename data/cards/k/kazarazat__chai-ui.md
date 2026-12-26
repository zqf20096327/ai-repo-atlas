# kazarazat/chai-ui

⭐ 18 · TypeScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/kazarazat/chai-ui) · [官网](https://chai-ui.com) · 个人维护

**面向 AI 模型交互的 React/Vue/Svelte 组件库**

一套针对 AI 模型交互场景的前端组件库，支持 React 18.3/19、Vue 3.5、Svelte 5 与 shadcn/ui 应用。提供 Composer 提示栏（图像/视频/音频/文本/代码/世界模型）、MediaAnalyzer、ResultCard、EditCard、SidePanel、InteractiveResponse 等组件，通过统一接口在 Fal.ai、OpenRouter、Vercel AI Gateway 或自建引擎上调用模型。样式基于 Material Design 3 与用户 design tokens，组件经 axe 浏览器测试以支持 WCAG 2.2 AA。API key 由服务端路由注入，不经前端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供提示栏、结果卡、图片区域编辑、Agent 交互回复等 6 类 AI 交互组件
- 统一接口运行于 Fal.ai、OpenRouter、Vercel AI Gateway 或自建引擎
- 读取 shadcn/ui 变量适配既有主题，或使用内置 Material Design 3
- 提供 DESIGN.md 与 skills/chai-ui 技能文件供 AI agent 使用

## 适用场景

- 为 AI 应用搭建图像/视频/音频生成的前端界面
- 在既有 shadcn/ui 应用中接入生成式模型交互组件
- 构建带表单/按钮等可交互元素的 Agent 回复界面

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L14: **A design system for AI model interactions.** UI kits give you a prompt
> L17: result. Material Design 3, styled by your tokens. Runs on Fal.ai,
> L43: pnpm add @chai-ui/react @chai-ui/core @chai-ui/tokens   # React 18.3 or 19

## 星数曲线

```mermaid
xychart-beta
    title "kazarazat/chai-ui 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-10", "2026-12-26"]
    y-axis "stars" 16 --> 19
    line [17, 18, 18]
```

2026-11-27 17 → 2026-12-26 18（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `b5b51536991c` · [字段定义](../../DATASET.md)*
