# agentgeex/shardkit

⭐ 31 · TypeScript · MIT · 推送 2026-11-28 · [GitHub](https://github.com/agentgeex/shardkit) · [官网](https://agentgeex.github.io/shardkit/) · 个人维护 · 中文 README

**可复制进项目的 React 后台管理页面与组件库（27 页面+42 组件）**

一个非 npm 依赖的 copy-in UI 组件集：以 registry-items 目录为最小复制单元（index.tsx 源码 + demo.tsx 预览 + meta.json 依赖声明），提供 27 个完整后台页面案例（CRUD、表格、表单、仪表盘、DAG 计划流）和 42 个 UI 基元，通过分类树、标签与模糊搜索查找并预览，然后复制进使用者自己的项目。技术栈为 Refine + Tailwind CSS + shadcn/ui 模式，支持 zh-CN/en-US 双语，运行离线、无 CDN。registry.json 为机器可读清单，声明每个条目的依赖与文件，供 AI agent 直接选取接入；本地运行需 Node.js ≥ 20。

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

- copy-in 消费模式：复制 index.tsx 并安装其声明依赖即可，无需把 ShardKit 加入依赖
- 27 个完整可运行的页面案例（CRUD 双布局、仪表盘、DAG 计划流、表单、搜索、详情）
- registry.json 机器可读清单，声明 deps 与 files，供 agent 无需猜测导入即可接线
- Playwright 驱动的 28 个验证脚本对 UI 做数值断言

## 适用场景

- 为后台管理和内部工具快速搭一个可用的 CRUD 页面
- 搭仪表盘、带播放的 DAG 计划流等完整页面
- 让 AI agent 从 registry 直接挑组件组装页面

## 场景标签

 · 领域:前端开发/UI 组件

## 证据(README 行号)

> L75: **Building an AI agent console?** The registry is machine-readable: `registry.json` lists every
> L92: |**Audience**|Developers / teams / agents who need to *find* a reusable UI fragment and *lift* it|
> L152: - **Offline by design** — no CDN, no runtime network calls; icons are bundled `lucide-react`.

## 星数曲线

```mermaid
xychart-beta
    title "agentgeex/shardkit 星数(近 4 点)"
    x-axis ["2026-11-29", "2026-12-16", "2026-12-25", "2026-12-26"]
    y-axis "stars" 29 --> 32
    line [31, 30, 31, 31]
```

2026-11-29 31 → 2026-12-26 31（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `90718f362865` · [字段定义](../../DATASET.md)*
