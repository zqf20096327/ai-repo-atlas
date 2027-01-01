# L123121/Agent-Page-Builder

⭐ 42 · TypeScript · 推送 2026-11-02 · [GitHub](https://github.com/L123121/Agent-Page-Builder) · 个人维护 · 中文 README

**面向设计者的 AI 对话式低代码页面搭建平台**

Vue 3 + TypeScript 前端画布编辑器与 FastAPI 后端组成的低代码页面搭建平台，内置 LangGraph Agent 提供对话式页面生成与编辑。编辑器侧覆盖 11 种组件拖拽、撤销重做、版本管理、74 种 CSS 动画、API 数据绑定与 HTML 导出；Agent 侧采用工具白名单、隔离画布快照验证与自动修复闭环，带 SSE 流式输出和 Human-in-the-loop 挂起恢复。后端提供 JWT 双 token 认证与页面归属隔离。backend/eval 提供三层评测体系（31 条 golden 任务、规则打分、LLM-as-Judge）与 mock/live 双模式回归。需 Node 与 Python 环境本地部署。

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

- LangGraph 阶段路由 + 工具白名单，隔离快照验证后生成差异
- 31 条 golden 任务三层评测：规则打分 + LLM-as-Judge + mock/live 双模式
- JWT 双 token 认证、页面归属隔离与公开分享只读链接
- SSE 双通道流式输出与 interrupt 挂起恢复的交互式生成

## 适用场景

- 通过对话让 AI 生成活动海报、表单、问卷等页面再手动微调
- 拖拽搭建页面并导出为自包含 HTML 文件
- 为页面生成 Agent 建立回归评测与防劣化门禁

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: 基于 **Vue 3 + TypeScript + Vite** 的可视化低代码页面搭建平台，搭配 **Python FastAPI** 后端和 **LangGraph AI Agent**。
> L46: |拖拽编辑|组件拖入画布，支持移动/缩放/旋转/多选|
> L55: |AI 生成|对话式页面生成，LLM 自主决策|

## 星数曲线

```mermaid
xychart-beta
    title "L123121/Agent-Page-Builder 星数(近 4 点)"
    x-axis ["2026-12-19", "2026-12-24", "2026-12-30", "2027-01-01"]
    y-axis "stars" 39 --> 43
    line [40, 41, 42, 42]
```

2026-12-19 40 → 2027-01-01 42（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `7dd35bebc131` · [字段定义](../../DATASET.md)*
