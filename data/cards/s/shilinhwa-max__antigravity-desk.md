# shilinhwa-max/antigravity-desk

⭐ 3 · JavaScript · MIT · 推送 2026-12-14 · [GitHub](https://github.com/shilinhwa-max/antigravity-desk) · 个人维护 · 中文 README

**Antigravity CLI 的跨平台桌面客户端，管理本地编码 agent 多任务**

开源 Electron 桌面客户端，包装 Antigravity CLI（agy）与本地 magpie 网关：内置 Gemini Web 登录（隔离窗口自动捕获会话 Cookie，含无痕浏览器与手动粘贴回退），按 N 个 Google 账号提供 2×N 并行会话与逐任务停止控制，支持斜杠命令、@提及、图片附件、Git Diff 审查、文件树、内置终端与 MCP/Skills 管理器。Windows 版捆绑 agy/magpie 开箱即用；macOS/Linux 需本地安装二者。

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

- 内置隔离登录窗口捕获 Gemini Web 会话 Cookie，含回退方式
- 2×N 并行会话，独立会话状态与活动看门狗防超时
- Overview 面板：Git Diff、文件树、内置终端、MCP/Skills 管理
- Windows 安装包捆绑 agy 与 magpie，双击即用

## 适用场景

- 用 Gemini Web 订阅额度在本地并行跑多个编码 agent 任务
- 以图形界面管理 agy 对话、文件附件与命令历史
- 在一个面板里审查 Git Diff 并操作终端与 MCP 插件

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L9: **Antigravity Desk** is an open-source, cross-platform Electron desktop client for the Antigravity CLI (`agy`) and l
> L38: - `src/main/` — Electron main process: `agy` parallel `Engine`, sidecar `magpie` gateway manager, `gemini-auth` iso

## 星数曲线

```mermaid
xychart-beta
    title "shilinhwa-max/antigravity-desk 星数(近 2 点)"
    x-axis ["2026-12-16", "2026-12-17"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-16 3 → 2026-12-17 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `1c32da072d1d` · [字段定义](../../DATASET.md)*
