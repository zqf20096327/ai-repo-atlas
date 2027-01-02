# veyralabsgroup/webcloner

⭐ 10 · JavaScript · 推送 2026-06-08 · [GitHub](https://github.com/veyralabsgroup/webcloner) · 组织维护

**给 Claude Code 等 AI 编码 agent 用的网页视觉克隆技能**

一个面向 AI 编码 agent 的技能包：把落地页、营销站、作品集、电商店面克隆为 Next.js 复刻。提供 7 阶段流程脚本——DOM/资产/动画/技术栈提取（Scrapling）、计算样式捕获（Playwright）、五维并行规格分析、git worktree 并行构建、组装，以及基于 pixelmatch 的像素级截图 QA 与自动视觉反馈循环。不适用于 SaaS 仪表盘、后台、鉴权与结账流程。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 7 阶段克隆流程：侦察→基础→规格→并行构建→组装→QA→视觉反馈循环
- 五维并行 agent 分析布局/字体/颜色/间距/组件后合并为区块规格
- pixelmatch 截图对比生成红色 diff 图与 PASS/WARN/FAIL 判定
- 自动视觉循环：Claude Vision 读 diff、打补丁、迭代至 PASS

## 适用场景

- 把现有落地页复刻为 Next.js 站点
- 用自己的设计参考重建页面样式
- 对克隆结果做像素级视觉验收

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: Clone any landing page, marketing site, portfolio, or ecommerce storefront into a pixel-accurate Next.js replica. Wo
> L55: Manual — copy to your agent's skills directory:

## 星数曲线

```mermaid
xychart-beta
    title "veyralabsgroup/webcloner 星数(近 2 点)"
    x-axis ["2026-12-28", "2027-01-02"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-28 10 → 2027-01-02 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `fe2ee0461d10` · [字段定义](../../DATASET.md)*
