# andrew-shwetzer/human-experience

⭐ 10 · JavaScript · MIT · 推送 2026-03-10 · [GitHub](https://github.com/andrew-shwetzer/human-experience) · [官网](https://github.com/andrew-shwetzer/human-experience) · 个人维护

**Claude Code 的视觉 UX 模拟插件：自动走查页面并输出评分报告**

以 Claude Code Skill 形式分发的 UX 模拟引擎：用 Playwright 在 Chromium 中渲染页面，跨桌面/平板/移动三种视口捕获 36+ 张截图，点击按钮、填写表单、追踪 CTA 漏斗，再由 Claude 视觉分析生成含 7 维度评分、认知走查与修复优先级的 HTML 报告。提供 speed/onboard/compare/qa/loop/redesign 等模式，--signup 可用一次性邮箱测试注册流程。Playwright 捕获脚本可独立运行，分析部分需 Claude Code。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 3 视口同步捕获，含滚动深度、hover、表单与错误状态，共 36+ 截图
- 7 维度 UX 评分（First Impression 到 Interactive Quality，各 1-5 分）
- --loop 模式迭代修复直至 7 维度达到 5/5
- Playwright 捕获脚本（capture.mjs）可脱离 Claude 独立运行

## 适用场景

- 发布前自动走查网站各视口的交互与表单流程
- 对两个版本页面做并排 UX 对比
- 模拟首次访问者，追踪 time-to-value
- 循环迭代页面改动直到评分达标

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: **Automated UX testing powered by Claude's vision. Point it at any URL or local file, get a full simulation of a rea
> L47: That's it. Claude reads the skill prompt, runs the Playwright capture engine, analyzes the screenshots with vision,

## 星数曲线

```mermaid
xychart-beta
    title "andrew-shwetzer/human-experience 星数(近 2 点)"
    x-axis ["2026-12-25", "2026-12-26"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-25 10 → 2026-12-26 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `ec87503e0380` · [字段定义](../../DATASET.md)*
