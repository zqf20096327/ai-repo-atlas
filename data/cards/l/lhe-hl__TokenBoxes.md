# lhe-hl/TokenBoxes

⭐ 68 · JavaScript · 推送 2026-12-27 · [GitHub](https://github.com/lhe-hl/TokenBoxes) · [官网](https://tokenboxes.netlify.app/) · 个人维护 · 中文 README

**Windows 桌面小组件：汇总本机 AI 编程工具的 token 用量**

基于 Electron 的 Windows 桌面小组件，扫描本机已有日志文件（Claude Code、Codex、Antigravity、Zcode、DeepSeek Harness、WorkBuddy 六个来源），将 token 用量拆分为新输入/输出/缓存写入/缓存命中四种口径，按模型与日期范围展示热力图与折线图，并按官方公开单价估算成本。只读本地文件、不发起网络请求，聚合结果存于本地账本，原始日志清理后历史数据保留。开发版需 Windows + Node.js ≥ 22.5。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 六个本地 AI 编程工具日志来源一键切换与汇总
- 缓存拆分口径：新输入/缓存命中/缓存写入与命中率计算
- 增量扫描+本地账本，日志被清理后历史数据保留
- 完全离线运行，不上传数据、不发网络请求

## 适用场景

- 查看各 AI 编程 CLI 的每日/每小时 token 消耗
- 按模型定价估算本地 AI 编程成本
- 追踪缓存命中率以核对计费口径

## 场景标签

 · 领域:开发者工具/AI 用量监控

## 证据(README 行号)

> L9: 它只读取你电脑上已有的本地日志——Claude Code、Codex、Antigravity、Zcode、DeepSeek Harness、WorkBuddy 各家 CLI 干了多少活、烧了多少缓存、花了多少钱，一目了然。不需要登录
> L27: 应用扫描以下本机文件（均可通过环境变量重定向）：
> L44: - 只读本地文件，**不上传任何数据，也不发起任何网络请求**

## 星数曲线

```mermaid
xychart-beta
    title "lhe-hl/TokenBoxes 星数(近 4 点)"
    x-axis ["2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 6 --> 73
    line [11, 50, 68, 68]
```

2026-12-26 11 → 2026-12-29 68（+57）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `a30ca2e88a39` · [字段定义](../../DATASET.md)*
