# interfere-inc/landmines

⭐ 898 · TypeScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/interfere-inc/landmines) · [官网](https://www.npmjs.com/package/@interfere/landmines) · 组织维护

**约束 AI 生成代码的 Oxlint 规则集：阻止 mock 掩盖与 flake 掩饰**

一组 Oxlint 插件规则，针对 coding agent 产出的测试代码中掩盖失败的模式：如用测试替身替换依赖、固定 sleep 等待竞态、重试掩盖 flake、调高超时、空 catch 吞错、条件断言等，每条规则失败时给出修改指引。规则按 correctness/suspicious/pedantic/style/restriction 分层配置，可叠加或单独注册。要求 Oxlint 1.81+ 与 Node 22.18+，通过 bun/npm 安装后在 .oxlintrc.json 中扩展配置使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 检测测试替身、固定 sleep、flake 重试、空 rejection handler 等 18 类模式
- 错误信息直接告知 agent 或人类应如何修改
- 按 Oxlint 分类提供 recommended/correctness/suspicious 等分层配置
- 支持对相对路径 helper 的静态解析跟随与自定义选项扩展

## 适用场景

- 对 AI agent 生成的测试代码做 CI 质量把关
- 团队统一约束测试中 mock、sleep、重试的使用策略
- Cloudflare Workers/Vitest/Playwright 项目规范测试写法

## 场景标签

 · 领域:开发工具/代码质量

## 证据(README 行号)

> L3: Oxlint rules that keep AI-written code honest.
> L5: Coding agents are fast, and they optimise for green checks. Left alone, they
> L14: Built and used in production at Interfere.

## 星数曲线

```mermaid
xychart-beta
    title "interfere-inc/landmines 星数(近 23 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-23"]
    y-axis "stars" 686 --> 917
    line [705, 755, 805, 823, 824, 827, 835, 851, 856, 864, 869, 875, 879, 884, 886, 887, 888, 892, 893, 896, 897, 896, 898]
```

2026-11-24 705 → 2026-12-23 898（+193）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `794129ef7817` · [字段定义](../../DATASET.md)*
