# getcallback/callback

⭐ 3 · JavaScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/getcallback/callback) · [官网](https://getcallback-app.vercel.app) · 个人维护

**面向软硬件工程师的求职 agent：筛选职位并备好申请材料**

运行在用户本地 Mac/Windows/Linux 桌面的求职应用，由个人开发者维护。它从公司自建招聘页等来源抓取职位，读取职位内容并给出匹配度评分与问题提示（如已关闭或疑似虚假职位），对合适的职位生成一页简历、求职信和表格答案，并查找可联系的招聘负责人；后续覆盖跟进提醒、面试练习与 offer 解读。AI 能力通过 Claude Code 实现，需要付费 Claude 订阅，用户必须自行点击提交与发送。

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

- 本地运行，无分析埋点与服务器，隐私数据留在本机
- 基于用户的 Claude Code 订阅运行，逐职位约 8 次 Claude 调用
- 自动安装 Claude Code、Git、Node.js 与 Chromium（Playwright）
- 每天早晨搜索并准备最多 6 份待发申请

## 适用场景

- 被裁员后系统性筛选公司官网职位并准备申请材料
- 申请前识别已关闭或疑似虚假的职位
- 面试前基于已提交的简历与求职信做针对性练习
- 收到 offer 后逐条解读条款与缺失项

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L23: Callback is an app for your own Mac, Windows or Linux computer. It finds jobs on companies' own hiring pages, reads
> L57: - **A paid Claude plan.** Callback does its thinking with Claude Code, signed in as you. It uses your plan's limits

## 星数曲线

```mermaid
xychart-beta
    title "getcallback/callback 星数(近 2 点)"
    x-axis ["2026-12-28", "2026-12-29"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-28 3 → 2026-12-29 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `cfa594cb31be` · [字段定义](../../DATASET.md)*
