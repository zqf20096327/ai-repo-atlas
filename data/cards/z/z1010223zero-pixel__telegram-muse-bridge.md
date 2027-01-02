# z1010223zero-pixel/telegram-muse-bridge

⭐ 20 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/z1010223zero-pixel/telegram-muse-bridge) · 个人维护 · 中文 README

**自托管 Telegram/WeChat 网关，远程控制 Meta Muse AI 助手**

基于官方 Meta Muse Gadget SDK 构建的桥接网关，让用户通过 Telegram 与 WeChat（iLink）通道访问 Meta Muse AI 助手。提供两种部署模式：VM 内零服务器桥接与 VPS 24/7 多账户网关；核心机制包括按需唤醒/自动休眠云 VM、SQLite WAL 持久化投递账本、原生审批卡片、/screen 与 /watch 云浏览器截图预览、零公网端口长轮询。Mode 2 为纯 Python 标准库实现，无 pip 依赖；WeChat 组件需单独安装依赖。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Telegram + WeChat 双通道，零 webhook、零公网端口长轮询
- 按需唤醒休眠云 VM，空闲自动断开，零空闲连接成本
- SQLite WAL 持久化账本与跨进程 wake/sleep 租约，支持 kill -9 后恢复
- 原生审批卡片与 /screen、/watch 云浏览器截图/实时预览

## 适用场景

- 通过 Telegram/WeChat 随时远程指挥自己的 Meta Muse AI 助手
- 在 VPS 上以单网关托管多个 Muse 账户并保持 24/7 在线
- 在 Telegram 上审批 Muse 的敏感操作并查看云浏览器画面
- 避免 Muse 云 VM 空闲时段产生连接与费用

## 场景标签

`AI 助手` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L15: > **Control your Meta Muse AI assistant from Telegram and WeChat with zero public ports, zero webhooks, and zero id
> L23: - **Mode 2 — 24/7 VPS Multi-Account Gateway (Recommended)**: A lightweight, stdlib-only Python daemon keeps your Te

## 星数曲线

```mermaid
xychart-beta
    title "z1010223zero-pixel/telegram-muse-bridge 星数(近 11 点)"
    x-axis ["2026-12-04", "2026-12-12", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-26", "2026-12-30", "2027-01-02"]
    y-axis "stars" 2 --> 21
    line [3, 4, 5, 8, 10, 12, 14, 15, 16, 20, 20]
```

2026-12-04 3 → 2027-01-02 20（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `a4cab9dbeaef` · [字段定义](../../DATASET.md)*
