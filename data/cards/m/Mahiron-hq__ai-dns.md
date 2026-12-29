# Mahiron-hq/ai-dns

⭐ 31 · Rust · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/Mahiron-hq/ai-dns) · 个人维护

**为 ChatGPT/Claude/Gemini 等自动挑选可用 smart DNS 的工具**

面向 Windows 和 Linux 的 smart DNS 选择与切换工具，服务对象是受地区限制的 AI 服务（ChatGPT、Claude、Gemini、Grok、Copilot 等）用户。程序并行检查已知服务器清单，逐个服务验证代理实际行为（区域、API 响应、证书、TLS 中断），将所有必要服务均通过的服务器设为主服务器并记录每一项更改，关闭时精确回滚。支持 GUI 与 CLI、定时自动检查、DNS-over-HTTPS 回退，且与 zapret、GoodbyeDPI、VPN 等共存时进入保守模式。README 声明不适用于法律封锁的资源。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 并行测试所有已知服务器，并为每个服务验证代理行为（区域、API、证书、TLS 中断）
- 记录每一项更改，并在退出时恢复 AI-DNS 所做更改
- 在使用 zapret、GoodbyeDPI 或 VPN 时采用保守模式并警告冲突
- GUI 和 CLI（ai-dns enable/check/disable），支持俄语和英语界面

## 适用场景

- 我想使用 ChatGPT/Claude，但直接连接受地区限制
- 切换到 smart DNS 服务器后需要安全地恢复所有系统 DNS 设置
- 已在运行 zapret/VPN，且仅希望将服务域通过 smart DNS 路由

## 场景标签

 · 领域:网络工具/DNS

## 证据(README 行号)

> L3:  Подбор рабочего smart DNS для ChatGPT, Claude, Gemini и других AI-сервисов с точным откатом
> L22: который сервер действительно выдаёт, и включает лучший. Всё, что программа меняет, она записывает и
> L41: - По умолчанию через smart DNS идут только домены проверяемых сервисов, остальной интернет

## 星数曲线

```mermaid
xychart-beta
    title "Mahiron-hq/ai-dns 星数(近 12 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-04", "2026-12-10", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-23", "2026-12-25", "2026-12-27", "2026-12-29"]
    y-axis "stars" 8 --> 33
    line [10, 11, 13, 14, 15, 17, 26, 28, 29, 30, 31, 31]
```

2026-11-29 10 → 2026-12-29 31（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `3b25d18cd92a` · [字段定义](../../DATASET.md)*
