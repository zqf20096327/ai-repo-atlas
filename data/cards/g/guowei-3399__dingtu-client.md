# guowei-3399/dingtu-client

⭐ 3 · JavaScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/guowei-3399/dingtu-client) · [官网](https://dingtu.noyapi.cn/demo?utm_source=github&utm_medium=repo_about&utm_campaign=oss_v022) · 组织维护 · 中文 README

**17 款 AI 工具的多账号切换、多开隔离与配额监控工作台**

Electron 桌面端与 Android Kotlin 端双客户端，为 17 款 AI 编程助手、CLI Agent 与网页对话工具提供统一入口：多账号凭据导入与原子切换、CLI 目录隔离与环境变量绑定（CODEX_HOME/CLAUDE_CONFIG_DIR 等）、Chromium 分区多开、5h/周额度实时看板、2FA TOTP 管理与用量聚合。内置 sing-box 1.14.2 提供本地基础代理（127.0.0.1:17899）与 Android VpnService 分流；提权 TUN 与环境指纹/防风控模块在开源版中已剥离，完整版由官网分发。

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

- 17 款 AI 应用注册表：检测、鉴权导入、切号、多开与用量统计统一入口
- 多实例隔离：CLI 环境变量根目录、IDE --user-data-dir、Chromium persist 分区
- 5h/周双维度配额看板与定时唤醒调度、TOTP 令牌管理
- 凭据写入系统安全存储（Credential Manager/Keychain/Secret Service/Keystore）

## 适用场景

- 同一台机器为 Claude Code、Codex 等 CLI 管理多个账号并并行多开
- 查看各账号 5 小时窗口与周额度后一键切换账号
- 网页版 ChatGPT/Claude 多账号独立登录态并行使用
- Android 端按应用勾选 AI 应用走代理并查看用量

## 场景标签

 · 领域:开发者工具/AI 工作台与网络接入

## 证据(README 行号)

> L13:  面向 AI 开发者与效率团队的受控网络 + 17 款 AI Agent 多账号 / 多开统一工作台
> L83: 定途 2.0 桌面工作台（`assistant-catalog.js`）原生收录全部 **17 款** 主流 AI 编程助手、命令行 Agent、自动化任务平台与大模型网页工作台，统一在一个入口完成检测、鉴权导入、切号、多开、用量
> L95: ||`claude-code`|**Claude Code**|CLI 独立 `CLAUDE_CONFIG_DIR` 多开 + 额度同步 + 本地会话用量统计|

## 星数曲线

```mermaid
xychart-beta
    title "guowei-3399/dingtu-client 星数(近 2 点)"
    x-axis ["2026-12-09", "2026-12-11"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-09 3 → 2026-12-11 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `ae98759822b2` · [字段定义](../../DATASET.md)*
