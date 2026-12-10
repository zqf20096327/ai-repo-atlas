# noemit/tardigrade

⭐ 12 · TypeScript · MIT · 推送 2026-06-30 · [GitHub](https://github.com/noemit/tardigrade) · 个人维护

**AI 代理驱动真实浏览器，对 Web 应用做 UX/功能审计**

Tardigrade 是一个合成用户测试/产品审计桌面应用：接收一个 URL，通过 Playwright 启动真实浏览器探索网页，逐步采集截图、DOM 快照、控制台日志与网络错误，再按内置或自定义 UX/功能/转化评估标准打分，结果在 Electron 仪表盘中以可回放会话和带证据的 finding 卡片呈现。要求多模态视觉模型（截图驱动 agent），后端 SQLite 本地存储，含 token 成分档控制、成本统计与无 API key 的 Mock 模式。当前为早期 MVP，暂无汇总报告。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Playwright 驱动真实浏览器，逐步采集截图/DOM/控制台/网络证据
- 按内置与自定义 rubric 打分，每条 finding 关联截图证据
- 支持任意 OpenAI 兼容端点，内置多厂商预设
- Mock LLM 模式支持离线无 key 测试

## 适用场景

- 上线前对生产站点或 localhost 应用做合成用户测试
- 按自定义评估标准重复执行可分享的 UX 审计
- 会话回放与截图证据定位交互问题

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5:  A synthetic user-testing / product auditor that drives a real browser, explores your web app like a user, and score
> L26: Tardigrade uses a fast multimodal LLM to drive a real browser, explore web apps, and score them against built-in an
> L45: 2. It launches a real browser via Playwright and explores the app like a synthetic user.

## 星数曲线

```mermaid
xychart-beta
    title "noemit/tardigrade 星数(近 3 点)"
    x-axis ["2026-12-05", "2026-12-06", "2026-12-10"]
    y-axis "stars" 9 --> 13
    line [10, 12, 12]
```

2026-12-05 10 → 2026-12-10 12（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `feeec44002a6` · [字段定义](../../DATASET.md)*
