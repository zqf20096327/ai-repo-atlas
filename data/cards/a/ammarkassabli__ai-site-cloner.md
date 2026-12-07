# ammarkassabli/ai-site-cloner

⭐ 121 · HTML · MIT · 推送 2026-12-06 · [GitHub](https://github.com/ammarkassabli/ai-site-cloner) · 个人维护

**把在线网站测量式克隆为可维护 Next.js 应用的平台**

通过 Playwright 脚本化提取目标网站的 computed style、资源、断点与交互状态，生成规格文件；由规格完整性门禁拦截不完整规格，再由并行 builder agent 构建 Next.js 组件化代码，pixelmatch 打分在三视口各需 95% 匹配方可通过；支持整站爬取、换牌重样式、中断续跑与定向修复循环。要求 Windows 10/11、PowerShell 5.1+ 与 Node 22+。作者声明仅用于自有平台、找回源码或学习用途，非 MIT 许可覆盖克隆对象内容。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Playwright 测量式提取（computed style/断点/交互状态差分），非截图推断
- 规格完整性门禁 + 并行 builder agent 在隔离 worktree 构建
- pixelmatch 三视口 95% 阈值的评分式 QA 与 CSS 属性级差异报告
- restyle 流程可换品牌色/字体/logo/文案而不动布局

## 适用场景

- 把自己平台的站点复刻为可维护的 Next.js 代码库
- 找回丢失源码的旧网站并继续开发
- 换品牌配色与文案后复用已验证的布局

## 场景标签

`编码 Agent` `浏览器自动化` `网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L7: AI Site Cloner turns any live website into a pixel-accurate, fully working Next.js application by measuring rather t
> L47: - A spec-completeness gate that blocks incomplete work before it reaches a builder, plus parallel builder agents th
> L69: **Bring your own agent.** The extraction and QA tooling is plain Playwright, so any supported agent can drive it. T

## 星数曲线

```mermaid
xychart-beta
    title "ammarkassabli/ai-site-cloner 星数(近 3 点)"
    x-axis ["2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 36 --> 128
    line [43, 121, 121]
```

2026-12-05 43 → 2026-12-07 121（+78）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `2cbba6ac8825` · [字段定义](../../DATASET.md)*
