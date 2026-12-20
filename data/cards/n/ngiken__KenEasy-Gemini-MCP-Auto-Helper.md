# ngiken/KenEasy-Gemini-MCP-Auto-Helper

⭐ 26 · JavaScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/ngiken/KenEasy-Gemini-MCP-Auto-Helper) · [官网](https://chromewebstore.google.com/detail/keneasy-gemini-mcp-auto-h/dbhnboponfjmdpmkdnbbkdnibghhgmga?hl=zh_CN) · 个人维护 · 中文 README

**Gemini MCP 工作流自动化扩展：自动放行权限并连续对话**

一款 Manifest V3 浏览器扩展，运行于 Google Gemini 网页：自动点击 MCP 工具的「始终允许」授权按钮（黑名单排除 Deny/Delete 等破坏性按钮），任务中断时自动点击「继续」并发送续跑消息，锁定 Gemini 4 系列模型与思考等级。内置 WebRTC/Web Worker/SW 心跳等后台保活防止标签页冻结，配超时桌面通知、每日/单任务上限、高风险操作（git push、删除、发布）暂停门等熔断机制。支持 4 语言界面与明暗主题，100% 本地执行、无数据收集。可通过 Chrome 商店一键安装或开发者模式加载解压包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自动点击 MCP 工具「始终允许」，严格排除破坏性按钮
- 自动「继续」与瞬态错误重试，配合后台标签页保活机制
- 6 层熔断保护：配额/完成信号/停滞循环/高风险操作暂停门
- 4 语言（EN/简体/繁體/日本語）与明暗双主题悬浮 HUD

## 适用场景

- 在 Gemini 里跑多步编码或 MCP 工具链，不想反复手动点允许
- 长时间后台运行 Gemini 任务，切走其他应用也不中断
- 在 `git push`、删除、发布等高风险步骤前要求人工确认

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3:  Hands-free automation for Google Gemini + MCP tools.
> L24: Running multi-step coding or MCP workflows in Google Gemini usually means babysitting the tab and clicking **Always
> L26: - **Auto-Approve MCP Tools** — Automatically clicks **Always allow** (with optional **Allow once** fallback) for De

## 星数曲线

```mermaid
xychart-beta
    title "ngiken/KenEasy-Gemini-MCP-Auto-Helper 星数(近 12 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-12-02", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-17", "2026-12-19", "2026-12-20"]
    y-axis "stars" 14 --> 27
    line [15, 16, 17, 21, 20, 21, 22, 23, 24, 25, 26, 26]
```

2026-11-22 15 → 2026-12-20 26（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `85672dab63ef` · [字段定义](../../DATASET.md)*
