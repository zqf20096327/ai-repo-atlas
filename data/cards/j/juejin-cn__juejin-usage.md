# juejin-cn/juejin-usage

⭐ 167 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/juejin-cn/juejin-usage) · [官网](https://juejin.cn/aiusage/dashboard) · 组织维护 · 中文 README

**AI 编码工具 Token 用量追踪器：本地记录、云端同步、用量排行**

面向使用 AI 编码工具（Claude Code、Codex、Gemini CLI 等）的开发者，采集本机已产生的 Token 用量与费用，提供面板展示、活动热力图、订阅剩余额度查看和可分享的会话小票。桌面客户端内置本地模型网关，可让多个编码工具共用同一组模型供应商配置；CLI 版通过 npm 安装并提供本地面板。采用本地优先架构，云端同步需主动开启且仅上报脱敏的 Token 计数。桌面端支持 macOS/Windows 安装包，CLI 需 Node.js >= 20。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自动采集本机 AI 编码工具的 Token 用量、费用与请求趋势
- 本地模型网关统一接管 Claude Code、Codex、Gemini CLI 等工具的供应商配置
- 会话小票导出，五种纸张风格可分享
- 本地优先架构，云端同步仅上报脱敏 Token 计数

## 适用场景

- 统计我各 AI 编码工具的真实 Token 花费与趋势
- 让多个 CLI 编码工具共用一组模型供应商配置
- 在掘金排行榜查看社区用量排名

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3:  Token 用量明细追踪工具，本地记录、云端同步， 看订阅额度、导出小票，用本地网关接管模型调用，也能在排行榜看谁用得多。
> L63: 在面板「网关」中开启本地模型网关，让 Claude Code、Codex、Gemini CLI、OpenCode、Qoder CLI、VS Code Chat 等工具共用同一组模型供应商，不必逐个工具单独配置。

## 星数曲线

```mermaid
xychart-beta
    title "juejin-cn/juejin-usage 星数(近 10 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-09", "2026-12-12", "2026-12-16", "2026-12-18", "2026-12-23"]
    y-axis "stars" 159 --> 168
    line [160, 161, 160, 161, 162, 163, 164, 166, 167, 167]
```

2026-11-24 160 → 2026-12-23 167（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `62452cc77c32` · [字段定义](../../DATASET.md)*
