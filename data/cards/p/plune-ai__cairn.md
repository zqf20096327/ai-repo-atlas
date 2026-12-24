# plune-ai/cairn

⭐ 40 · TypeScript · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/plune-ai/cairn) · [官网](https://plune.ai/cairn) · 组织维护

**自动巡检 Web 系统并生成 UI/API/单元/文档测试的 QA agent**

面向 Web 应用的自主 QA agent（Node.js/TypeScript CLI + 库）：用保存的登录会话进入应用，基于 ARIA 快照与截图观察页面并验证每个定位器，按 ISO/IEC/IEEE 29119-4 方法（等价类/边界值/决策表/状态迁移）设计测试用例，生成可运行的 @playwright/test 代码并自修复，经由 Langfuse 追踪评分与自我改进。区分 ATC（自动生成代码）与 MTC（留给人）两类用例，提供 design/automate/explore 三种模式，另含双身份 IDOR/越权 API 安全检查、离线回放查看器与交互式 TUI。需 Node.js 20+，浏览器为单独下载。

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

- 按 29119-4 方法设计用例并生成 POM 风格 @playwright/test 代码，含 keep-best 自修复
- ATC/MTC 区分：代码自动生成的用例与留给人工的用例分开
- 双身份 API 安全检查（WSTG-ATHZ-04 IDOR / WSTG-ATHZ-03 越权）
- --screencast 录制每场景 .webm 与 trace 时间码，cairn view 离线回放

## 适用场景

- 为登录后的 Web 应用自动生成并维护 Playwright 测试套件
- 在 CI 中定期巡检站点，发现 UI 缺陷与可访问性问题
- 对 staging API 做跨身份的 IDOR/越权检测
- 在审查新用例前回放 agent 操作录像

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L14: Autonomous QA agent (Node.js / TypeScript) that logs into a web app with a saved session, explores
> L17: Langfuse. A portable CLI + library for embedding into other TypeScript projects.

## 星数曲线

```mermaid
xychart-beta
    title "plune-ai/cairn 星数(近 7 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-30", "2026-12-07", "2026-12-16", "2026-12-23", "2026-12-24"]
    y-axis "stars" 34 --> 41
    line [35, 36, 37, 38, 39, 40, 40]
```

2026-11-25 35 → 2026-12-24 40（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `47bd657374b2` · [字段定义](../../DATASET.md)*
