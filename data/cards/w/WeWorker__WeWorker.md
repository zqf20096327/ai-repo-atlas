# WeWorker/WeWorker

⭐ 1,155 · JavaScript · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/WeWorker/WeWorker) · [官网](https://www.weworker.cc) · 组织维护 · 中文 README

**桌面 AI agent：自然语言驱动浏览器在网站执行实际操作**

Electron 桌面应用，将自然语言请求转换为真实网站操作：AI agent 选择 Adapter，通过 Chrome 扩展或内置 Toolkit 运行时执行，统一经 webcli call 入口调用。内置 33 个网站 Adapter，覆盖邮箱、购物、社交、内容、开发者工具等站点，另提供网站探索 agent 用于创建与维护 Adapter，支持定时任务、通知推送与本地站点记忆。登录、提交、支付等关键步骤由用户控制；任务内容会发送至用户所选的模型服务商。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 33 个内置网站 Adapter，覆盖邮箱、购物、社交、内容等站点
- 双运行时：Chrome 扩展 Adapter 与内置 Toolkit Adapter，共用 webcli call 入口
- 网站探索 agent：辅助创建、验证与维护 Adapter
- 支持定时任务、通知渠道与本地站点记忆

## 适用场景

- 跨网站收集、对比并汇总信息
- 自动查邮件、搜索内容、填写表单和运行定时任务
- 用 Adapter 描述网站工具并通过统一命令行调用
- 为常用网站贡献新的 Adapter

## 场景标签

`浏览器自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L21: WeWorker turns a natural-language request into real website actions. Its AI agent selects an Adapter and operates t
> L47: - **Multiple model providers:** Anthropic, Zhipu, DeepSeek, and compatible custom endpoints.

## 星数曲线

```mermaid
xychart-beta
    title "WeWorker/WeWorker 星数(近 21 点)"
    x-axis ["2026-11-22", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 173 --> 1289
    line [266, 330, 361, 412, 460, 498, 604, 707, 927, 1116, 1136, 1149, 1162, 1181, 1194, 1196, 1168, 1169, 1170, 1155, 1155]
```

2026-11-22 266 → 2026-12-21 1,155（+889）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-27 · 置信度 high · 依据 README sha `0cb4157693c0` · [字段定义](../../DATASET.md)*
