# arhxam/whoburnedmore

⭐ 13 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/arhxam/whoburnedmore) · [官网](https://whoburnedmore.com) · 个人维护

**汇总多款 AI 编码代理的 token 用量与成本，提交公共排行榜**

以 npm CLI 形式发布的用量统计工具：读取本机各 AI 编码代理留下的日志与数据库（自研读取器及 ccusage、tokscale），按天累加 token 与估算成本，提交到 whoburnedmore.com 的公共、好友或团队/组织排行榜并生成分享仪表盘；可用 --local 纯离线生成 HTML 报告。首次运行扫码绑定账号，之后由 15 分钟一次的后台同步保持数据新鲜。仅统计本地可读记录，不估算仅存在于厂商云端或无模型拆分的用量，不上传提示词与代码内容。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 读取 40+ 编码代理的本地日志与数据库，含 ccusage/tokscale 读取器
- 公共/好友/组织三种排行榜与分享仪表盘
- --local 离线模式生成 HTML 报告，无网络调用
- 声明不读取、不上传提示词、代码、文件内容与路径

## 适用场景

- 对比自己和朋友的 AI 编码 token 消耗
- 公司或黑客松团队汇总成员的 AI 用量排行
- 离线查看本机各编码代理的成本报表

## 场景标签

 · 领域:开发者工具/AI 编码用量监控

## 证据(README 行号)

> L15: `whoburnedmore` reads your local AI coding-agent usage (Claude Code, Codex, Gemini CLI,
> L18: the tokens and estimated cost, and **submits your daily totals to the whoburnedmore.com
> L19: server** so you land on the public leaderboard and get a shareable dashboard.

## 星数曲线

```mermaid
xychart-beta
    title "arhxam/whoburnedmore 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-12-04 13 → 2027-01-02 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `cfec64d82115` · [字段定义](../../DATASET.md)*
