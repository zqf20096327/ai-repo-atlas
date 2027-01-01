# oekazuma/svelte-vitals

⭐ 28 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/oekazuma/svelte-vitals) · [官网](https://oekazuma.github.io/svelte-vitals/) · 个人维护

**SvelteKit 应用的静态代码体检 CLI：上线前查六类问题**

面向 SvelteKit 项目的静态检查工具，读取源码而不运行应用，覆盖 Correctness、Accessibility、Performance、Security、Architecture、SEO 六类规则并输出加权 Health 分数；可检出可简化的 Svelte 5 runes 用法、低效数据加载、不可用的无障碍标记、缺失的 SEO 元信息。提供 console/json/sarif/html 等多种报告器，GitHub Actions 集成与 PR 内联标注，dev 服务器内置实时面板。当前为 0.x，规则 ID 与评分格式可能在小版本间变化。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 六类规则独立评分并汇总为加权 Health 分数
- agent 报告器输出可直接供 AI agent 执行的 Markdown 修复文档，在 Claude Code 等环境中自动选择
- GitHub Actions 零配置 PR 内联标注与 SARIF 上传
- vite dev 下提供可搜索过滤的实时 dashboard

## 适用场景

- 在 CI 中对每个 PR 运行静态检查并阻断合并
- 给 AI agent 提供 Markdown 格式的修复清单让它改代码
- 检查 SvelteKit 路由缺失的 title/Open Graph 等 SEO 标签
- 审计无障碍问题如无效 ARIA 与无名控件

## 场景标签

 · 领域:开发者工具/代码质量

## 证据(README 行号)

> L8:  Finds the Svelte worth fixing. Static checks for runes, effects, data loading, accessibility and SEO. No browser ne
> L22: svelte-vitals reads your SvelteKit app's source; it never runs the app. It reports patterns it can read from the co

## 星数曲线

```mermaid
xychart-beta
    title "oekazuma/svelte-vitals 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-27", "2027-01-01"]
    y-axis "stars" 24 --> 29
    line [25, 28, 28]
```

2026-12-02 25 → 2027-01-01 28（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `8ee8e009426b` · [字段定义](../../DATASET.md)*
