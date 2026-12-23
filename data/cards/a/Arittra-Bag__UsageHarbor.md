# Arittra-Bag/UsageHarbor

⭐ 4 · JavaScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/Arittra-Bag/UsageHarbor) · [官网](https://usage-harbor.vercel.app) · 个人维护

**本地桌面应用：汇总各 AI 编码工具的套餐额度与花费**

开源桌面应用（macOS/Windows/Linux，MIT），读取本机 AI 编码工具已生成的使用日志，显示每个账户的套餐额度余量、按模型/项目/会话拆分的成本（按公开 API 价格计价），并在额度越过阈值时发出通知。支持约 45 种工具来源、多账户多文件夹、菜单栏常驻显示、CLI 报表与 `serve` 远程查看模式。不读取登录文件、无遥测，账本只存 token 数不存提示词与回答；Linux 下关闭窗口即退出。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每账户套餐额度行，标注 Live/Snapshot/Estimated 及重置时间
- 读取工具已有日志，无需粘贴 API key、无账户与遥测
- Pareto 80/20 与 Gini 集中度分析成本驱动因素
- CLI 提供 daily/monthly/session/limits/digest/mcp 命令及本地 MCP 服务器

## 适用场景

- 同时使用多个 Claude Code/Codex/Copilot 账户时查看各账户余量
- 统计 AI 编码工具在模型与项目上的花费分布
- 在额度耗尽前收到通知并规划下一次会话
- 在服务器上通过 SSH 隧道查看远程机器的使用情况

## 场景标签

 · 领域:开发者工具/用量监控

## 证据(README 行号)

> L5:  One lightweight local cockpit for 45 AI coding tools: plan limits per account, Pareto cost drivers, session drill-d
> L27: Usage Harbor is a free desktop app for macOS, Windows and Linux. It reads the usage logs your AI coding tools alrea
> L92: |**About 45 tools**|35 sources, from Claude Code, Codex and Gemini CLI to Cline, Roo Code, Kilo Code, Zed, Antigrav

## 星数曲线

```mermaid
xychart-beta
    title "Arittra-Bag/UsageHarbor 星数(近 2 点)"
    x-axis ["2026-12-17", "2026-12-23"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-17 4 → 2026-12-23 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `11b96dd7d0eb` · [字段定义](../../DATASET.md)*
