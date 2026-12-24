# EdouardRichard/EzTest

⭐ 17 · Go · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/EdouardRichard/EzTest) · 个人维护 · 中文 README

**面向小型 QA 团队的 AI 端到端测试平台：需求到报告**

自托管的半自主端到端测试平台，覆盖 Web 应用与 HTTP API：从澄清需求开始，由 agent 团队设计场景与用例，用户确认后自动驱动真实 Chromium 浏览器与 HTTP 接口执行，产出 sha256 寻址的不可变证据、去重 issue 与按版本追加式报告（HTML 权威、PDF 由独立 worker 渲染）。人类只在需求澄清、设计对话与用例确认三个环节介入。面向希望获得 AI 加持但不放弃测试控制权的小型 QA 与工程团队。当前为 v0.2.4 预发布版本，Docker 部署路径未经维护者实际验证。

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

- 六步流程中仅前三步含人工判断点，其余由 agent 团队在确定性平台核心上自动执行
- 每个判定绑定内容寻址的不可变证据（sha256）
- 视觉断言：截图与基线像素 diff、阈值与环境指纹共同决定通过
- 探索链暴露需求→用例→结果→issue 的血缘关系

## 适用场景

- 给发布版本录入需求，自动生成并确认测试用例后执行回归
- 失败用例自动归类为 issue 并支持针对当前版本重测
- 导出带证据引用的 HTML/PDF 批次与版本报告

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L26: **EzTest is a self-hosted, AI-driven, semi-autonomous end-to-end testing platform for web
> L167: Chrome / Microsoft Edge), and an **OpenAI-compatible LLM endpoint** for the AI features (optional for

## 星数曲线

```mermaid
xychart-beta
    title "EdouardRichard/EzTest 星数(近 7 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-24"]
    y-axis "stars" 3 --> 18
    line [4, 10, 14, 15, 16, 17, 17]
```

2026-12-07 4 → 2026-12-24 17（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `cf04630ea286` · [字段定义](../../DATASET.md)*
