# qlheric/frontend-showcase

⭐ 6 · TypeScript · 推送 2026-12-17 · [GitHub](https://github.com/qlheric/frontend-showcase) · [官网](https://qlheric.github.io/frontend-showcase/) · 个人维护 · 中文 README

**前端开发者：三栈 monorepo 前端工程展示（含 AI Agent 工作台）**

pnpm monorepo 下的三套前端应用与共享包：Vue 3.5 运营中后台、React 19 实时数据指挥舱、Nuxt 4 SSR AI Agent 工作台，共享 DTCG 设计令牌与 Reka UI 组件库。工程机制包括 Style Dictionary 令牌三层构建、MSW 全量请求拦截、Playwright E2E、CI 三 job 与 axe 无障碍断言。Agent 工作台默认使用服务端确定性 Mock LLM，真实 openai-compatible 提供商路径自述未实测；三应用数据均为 Mock，无后端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三栈前端应用（Nuxt 4 SSR / React 19 / Vue 3.5）共享 294 枚 DTCG 设计令牌与 19 个无障碍组件
- Nuxt 4 Agent 工作台：Nitro BFF SSE 流式对话、@xyflow/vue 工作流画布、Three.js 3D 舞台
- MSW Mock 优先与确定性 Mock LLM，演示可复现、无外网依赖
- Playwright E2E 端口约定与 npmmirror 镜像下载指引

## 适用场景

- 参考多栈前端 monorepo 的工程组织与令牌共享方案
- 搭建带流式对话界面的 AI Agent 前端工作台
- 学习 10 万行虚拟滚动表与 WebGL 数据可视化的实现
- 基于 DTCG 令牌构建多主题设计系统

## 场景标签

 · 领域:前端工程/展示项目

## 证据(README 行号)

> L4: > 一个 pnpm Monorepo 下的三套生产级前端工程（**Vue 3.5 + React 19 / TS 7 + Nuxt 4 SSR**），共享 **294 枚 DTCG 2025.10 设计令牌**与 **19 个 Re
> L8: |**Forge · AI Agent 工作台**|`apps/agent-nuxt`|Nuxt 4 SSR、Three.js、Nitro SSE、@xyflow/vue、DOMPurify、Shiki|炽焰激光橙视觉、Three.
> L54: - **Mock 优先**：MSW 拦截全部请求；Agent 工作台使用服务端确定性 Mock LLM（真实提供商通过环境变量开启，密钥只在服务端）。演示可复现、无外网依赖。

## 星数曲线

```mermaid
xychart-beta
    title "qlheric/frontend-showcase 星数(近 5 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 7
    line [3, 4, 5, 6, 6]
```

2026-12-18 3 → 2027-01-02 6（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `ebc1f6b5a3df` · [字段定义](../../DATASET.md)*
