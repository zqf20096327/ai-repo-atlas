# plune-ai/cairn

⭐ 39 · TypeScript · Apache-2.0 · 推送 2026-12-07 · [GitHub](https://github.com/plune-ai/cairn) · [官网](https://plune.ai/cairn) · 组织维护

**自主 QA agent：登录探索 Web 应用并生成 UI/API/单元/文档测试**

基于 Node.js/TypeScript 与 Playwright 的自主 QA agent：使用保存的登录会话进入 Web 应用，通过 ARIA 快照与截图观察页面，验证每个 locator 后按 ISO/IEC/IEEE 29119-4 方法（等价类/边界值/判定表/状态迁移）设计测试用例，生成可运行的 @playwright/test 代码并自我校验与修复；可度量 UI 缺陷检查（axe 规则、文字裁剪、视觉 diff）与双身份 API 越权检测（IDOR/提权，输出 WSTG 编号）也可运行。区分 ATC（生成代码）与 MTC（留给人工）两类用例，提供 design/automate/explore 三种模式、TUI 界面与本地 .webm 回放。需 Node.js 20+ 与 API key；记录/管理/评测由独立的 Plune 层负责。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 探索式生成 UI 测试：ARIA 快照+截图观察，逐 locator 验证后设计 29119-4 用例
- 生成 @playwright/test 代码并带 keep-best 自修复；ATC/MTC 用例分类，人工项不生成代码
- 双身份 API 安全检查：跨两个 actor 的 IDOR 与提权检测，输出 WSTG-ATHZ-03/04
- 录制每场景 .webm 与 trace.zip，本地 view.html 离线回放并按步骤跳转

## 适用场景

- 为登录后的 Web 应用自动生成并维护 Playwright UI 测试套件
- 在 CI 前对 staging 环境做 API 越权/IDOR 探测
- 生成测试录像供人工审查后再批准用例
- 以库形式嵌入其他 TypeScript 项目做测试生成

## 场景标签

`浏览器自动化` `代码生成` · 领域:效率与自动化

## 证据(README 行号)

> L14: Autonomous QA agent (Node.js / TypeScript) that logs into a web app with a saved session, explores
> L16: generates runnable `@playwright/test` code, self-validates, self-repairs, and **self-improves** via
> L17: Langfuse. A portable CLI + library for embedding into other TypeScript projects.

## 星数曲线

```mermaid
xychart-beta
    title "plune-ai/cairn 星数(近 7 点)"
    x-axis ["2026-11-22", "2026-11-25", "2026-11-26", "2026-11-30", "2026-12-07", "2026-12-16", "2026-12-21"]
    y-axis "stars" 34 --> 40
    line [36, 35, 36, 37, 38, 39, 39]
```

2026-11-22 36 → 2026-12-21 39（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `2fe37b939add` · [字段定义](../../DATASET.md)*
