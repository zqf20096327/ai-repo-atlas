# ngiken/KenEasy-Gemini-MCP-Auto-Helper

⭐ 26 · JavaScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/ngiken/KenEasy-Gemini-MCP-Auto-Helper) · [官网](https://chromewebstore.google.com/detail/keneasy-gemini-mcp-auto-h/dbhnboponfjmdpmkdnbbkdnibghhgmga?hl=zh_CN) · 个人维护 · 中文 README

**Chrome 扩展：自动放行与续跑 Gemini 网页版 MCP 工作流**

一个运行在 Google Gemini 网页页面的浏览器扩展（Manifest V3），自动点击 MCP 工具的「始终允许」授权按钮与任务中的「继续」按钮，并自动重试瞬时错误；提供 Gemini 4 系列模型与思考级别的锁定与自动发现、双模式后台保活防止标签页冻结、悬浮 HUD 与四语言控制面板。安全机制包括熔断器：配额上限、每日任务数、停滞输出检测，以及 git push/删除/发布等高风险操作前的人工确认门。全部逻辑本地执行，不上传数据。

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

- 自动点击 Always allow 与 Continue，支持 Allow once 降级
- 双模式后台保活（WebRTC/Worker/心跳/Web Lock + 可选 CDP）
- Gemini 4 模型与思考级别锁定，自动发现新模型
- 6 层熔断：任务/每日上限、停滞检测、高风险操作暂停门

## 适用场景

- 在 Gemini 里跑多步编码或 MCP 工作流时免去反复手动点击
- 长时间任务最小化浏览器后仍持续推进
- 为 MCP 工具调用设置安全上限与高风险操作确认

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3:  Hands-free automation for Google Gemini + MCP tools.
> L24: Running multi-step coding or MCP workflows in Google Gemini usually means babysitting the tab and clicking **Always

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `0e8855a0de1d` · [字段定义](../../DATASET.md)*
