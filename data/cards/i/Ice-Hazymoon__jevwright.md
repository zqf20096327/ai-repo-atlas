# Ice-Hazymoon/jevwright

⭐ 15 · TypeScript · MIT · 推送 2026-11-07 · [GitHub](https://github.com/Ice-Hazymoon/jevwright) · [官网](https://www.npmjs.com/package/@hazymoon/jevwright) · 个人维护

**以用户操作步骤编写的浏览器业务流 E2E 测试工具**

jevwright 在 Chromium 中运行浏览器测试：测试以自然语言步骤编写，AI（TypeSafe Jev）在首跑时定位每步对应的页面控件并录制语义目标；后续回放不再调用模型，CI 中确定性运行且零成本。测试通过与否由代码判定（声明的请求、verify 回调读取数据库/API、不变量检查），失败按 product/agent/environment/model/timeout 归因并附截图与 Playwright trace。需 Node.js 22+ 与 Playwright 1.63+，AI 运行需 OpenRouter 或 Vercel AI Gateway key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 首跑录制语义控件目标，replay 模式无模型调用、零成本运行于 CI
- 通过与否由代码判定：声明请求、verify 回调、不变量与页面监视
- 失败五类归因（product/agent/environment/model/timeout）并附证据与 trace
- 每步隐式检查：异常、5xx、控制台错误、hydration 失配等

## 适用场景

- 为 Web 应用的业务流程编写自然语言 E2E 测试
- 在 CI 中以零模型成本回放测试作为合并门禁
- 页面改版后自动修复（heal）过期的录制路径
- 区分产品缺陷与 AI 操作失误的失败排查

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L9: jevwright opens your app in Chromium and hands one step at a time to TypeSafe's Jev, which picks the control the ste
> L21: - **The model finds controls; code decides the verdict.** A step is done when the request you declared succeeds, no

## 星数曲线

```mermaid
xychart-beta
    title "Ice-Hazymoon/jevwright 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 14 --> 16
    line [15, 15]
```

2026-12-04 15 → 2027-01-02 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `9f4c2534dbea` · [字段定义](../../DATASET.md)*
