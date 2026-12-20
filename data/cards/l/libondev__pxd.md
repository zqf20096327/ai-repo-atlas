# libondev/pxd

⭐ 20 · TypeScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/libondev/pxd) · [官网](https://pxd.libondev.cn/) · 个人维护 · 中文 README

**给 Vue 3 开发者的组件库，附 AI agent 驱动 UI 的桥接层**

面向 Vue 3.3+ 的通用 UI 组件库，内置亮/暗主题（CSS 变量切换）、PC 与移动端适配、动画关闭模式、焦点陷阱与 ARIA 无障碍支持、ESM tree-shaking 与完整 TypeScript 类型。特色是 agent bridge：通过 pxd/agent 的 snapshot/act/query 让 AI agent 读取页面并直接调用组件动作，支持 WebMCP 注册、逐步 allow 策略门控、敏感字段脱敏与观测接口；组件按需接入，不导入则无额外开销。README 声明项目处于活跃开发中，尚未可用于生产。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- agent bridge 通过 snapshot/act/query 让 AI agent 读取并驱动组件
- 每步 allow 策略门控、敏感字段脱敏、禁用控件拒绝调用
- WebMCP 注册与 observe/history 等观测接口
- 亮暗主题 CSS 变量切换与动画关闭（prefers-reduced-motion）模式

## 适用场景

- 为 Vue 3 项目搭建带主题与无障碍支持的界面
- 让 AI agent 以结构化方式操作页面组件而非截图点击
- 构建带 Bubble/Reasoning/ToolCall 等组件的聊天界面

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: A universal UI component library for Vue 3.3+. Built-in light/dark theme, PC & mobile ready, animation-free mode sup
> L16: - 🤖 **Agent-ready**: `pxd/agent` exposes components to AI agents through `snapshot` / `act` / `query`, with WebMCP 

## 星数曲线

```mermaid
xychart-beta
    title "libondev/pxd 星数(近 2 点)"
    x-axis ["2026-11-21", "2026-12-20"]
    y-axis "stars" 19 --> 21
    line [20, 20]
```

2026-11-21 20 → 2026-12-20 20（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `93e772bd0fea` · [字段定义](../../DATASET.md)*
