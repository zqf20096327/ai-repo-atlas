# qunqin24/Pulse

⭐ 675 · Swift · Apache-2.0 · 推送 2026-11-30 · [GitHub](https://github.com/qunqin24/Pulse) · [官网](https://github.com/qunqin24/Pulse/releases/latest) · 个人维护 · 中文 README

**给 AI 编码工具用户在屏幕边缘显示各服务用量额度的 macOS 监控**

开源的 macOS 菜单栏/屏幕边缘用量监控应用，读取本机已登录的 84 个 AI 编码服务（Claude Code、Codex、Cursor、GitHub Copilot 等）的用量端点或凭证，以圆环形式展示各账户额度、重置时间与消耗速率预测，并提供按天/模型/代理的 token 花费统计、货币换算、服务状态通知与 `--json` 脚本接口。无自有账户与服务器，密钥加密保存在本机。需 macOS 14+，通过 dmg 安装或用 Xcode（含 macOS 26 SDK）从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 84 个服务的用量圆环，数值取自服务自身上报
- 无 Pulse 账户与服务器，密钥加密存于本机
- burn-rate 预测与限额/重置/服务中断通知
- 54 个本地客户端的 token 花费统计与多货币换算

## 适用场景

- 同时订阅多个 AI 编码工具时在一处查看剩余额度
- 在限额触发前收到通知避免工作被打断
- 统计本地各客户端的 token 消耗与折算费用

## 场景标签

 · 领域:开发者工具/用量监控

## 证据(README 行号)

> L6:  A free, open-source macOS monitor that sits on the edge of your screen and shows every AI coding limit at a glance.
> L96: 84 services, each read the way the product itself works — its own usage endpoint, the editor's login, a local langu
> L100: - **No Pulse account, no Pulse server** — your Mac talks to the services you use, under your own logins.

## 星数曲线

```mermaid
xychart-beta
    title "qunqin24/Pulse 星数(近 22 点)"
    x-axis ["2026-10-30", "2026-10-31", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02"]
    y-axis "stars" 587 --> 683
    line [610, 612, 615, 595, 630, 632, 633, 634, 635, 637, 638, 639, 641, 644, 645, 646, 654, 658, 665, 670, 672, 675]
```

2026-10-30 610 → 2026-12-02 675（+65）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `5d9955c93d0e` · [字段定义](../../DATASET.md)*
