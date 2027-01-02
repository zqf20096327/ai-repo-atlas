# plune-ai/cairn

⭐ 41 · TypeScript · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/plune-ai/cairn) · [官网](https://plune.ai/cairn) · 组织维护

**自主探索 Web 应用并生成 UI/API/单元/文档测试的 QA agent CLI**

Node.js/TypeScript 编写的自主 QA agent：用保存的登录会话进入 Web 应用，通过 ARIA 快照与截图观察页面，按 ISO/IEC/IEEE 29119-4 方法（EP/BVA/决策表/状态迁移）设计测试用例，生成可运行的 @playwright/test 代码，并带自验证、自修复与基于 Langfuse 的自改进。提供 design/automate/explore 三种解耦模式、双身份 IDOR 与提权 API 安全检查、离线录屏回放查看器与交互式 TUI。以全局 CLI 与库两种形式提供，可嵌入其他 TypeScript 项目。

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

- 登录会话探索 + 29119-4 方法论用例设计（ATC 可自动化 / MTC 留人工）
- 生成 @playwright/test 代码并自验证、自修复（keep-best 策略）
- 双身份 API 安全检查（IDOR/提权，含 OWASP WSTG 编号）
- --screencast 记录 .webm 与 trace 时间码，离线 view.html 回放

## 适用场景

- 为登录后的 Web 应用自动生成并维护 Playwright 测试套件
- 对 staging API 做双身份越权与 IDOR 检测
- 审批前回看 agent 操作录屏与分步时间码
- 将测试生成能力作为库嵌入现有 TypeScript 工程

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L14: Autonomous QA agent (Node.js / TypeScript) that logs into a web app with a saved session, explores
> L17: Langfuse. A portable CLI + library for embedding into other TypeScript projects.

## 星数曲线

```mermaid
xychart-beta
    title "plune-ai/cairn 星数(近 6 点)"
    x-axis ["2026-12-03", "2026-12-07", "2026-12-16", "2026-12-23", "2026-12-31", "2027-01-02"]
    y-axis "stars" 36 --> 42
    line [37, 38, 39, 40, 41, 41]
```

2026-12-03 37 → 2027-01-02 41（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `b3c6147eec1f` · [字段定义](../../DATASET.md)*
