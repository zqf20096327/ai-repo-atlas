# klaus-2/dsh-redline

⭐ 15 · JavaScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/klaus-2/dsh-redline) · [官网](https://www.npmjs.com/package/dsh-redline) · 个人维护 · 中文 README

**DeepSeek Harness 的浏览器可视化反馈插件：标注 UI 并生成补丁上下文**

作为 DeepSeek Harness 的 web 插件运行的浏览器内设计评审与视觉反馈层：点击页面元素生成带 CSS 选择器、React/Vue/Svelte 源码映射、前后 CSS diff、微复现轨迹与脱敏截图的结构化 handoff payload，注入 agent 下一轮对话；另提供实时 CSS 工作台、WCAG 无障碍审计与一键 DOM 修复、矢量标注、Figma 叠图比对。零第三方运行时依赖，要求 Node.js >= 20，通过 dsh plugin 命令安装，回环服务器仅绑定 127.0.0.1。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 元素 pin 打包 CSS 选择器、组件源码 file:line、CSS diff 与脱敏截图发给 agent
- 读取 React Fiber / Vue / Svelte 调试元数据做源码映射
- 3–8 秒微复现录制：点击、console 错误与 4xx/5xx 请求
- WCAG AA 对比度等整页审计与一键实时修复

## 适用场景

- 前端开发中把 UI 问题精确指给 coding agent 修复
- 在浏览器里实时拖拽调整 margin/padding 并导出 CSS patch
- 对照 Figma 设计稿核验像素还原度
- 录制 bug 的点击与网络错误轨迹附到 pin 上

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L21: `dsh-redline` (**Redline Atelier**) is a zero-dependency visual feedback, live CSS workbench, bug micro-repro, and 
> L29: Describing a UI issue in prose loses the exact pointer. *"The CTA button looks tight and throws an error on double-

## 星数曲线

```mermaid
xychart-beta
    title "klaus-2/dsh-redline 星数(近 10 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-31"]
    y-axis "stars" 3 --> 16
    line [4, 6, 7, 8, 9, 10, 11, 14, 15, 15]
```

2026-12-01 4 → 2026-12-31 15（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `b9d11cb488ed` · [字段定义](../../DATASET.md)*
