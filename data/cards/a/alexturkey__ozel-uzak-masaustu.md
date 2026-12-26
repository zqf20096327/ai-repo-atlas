# alexturkey/ozel-uzak-masaustu

⭐ 57 · PowerShell · MIT · 推送 2026-12-21 · [GitHub](https://github.com/alexturkey/ozel-uzak-masaustu) · 个人维护

**面向非开发者的 AI agent 引导 Windows 远程桌面搭建教程与脚本**

一份土耳其语的分步教程仓库：用 Tailscale 组建私有网络（UDP 打洞，不通则加密中继），其上按 Windows 版本选择内置远程桌面（Pro）或 RustDesk（Home），实现不开端口、无固定 IP 的自有设备间远程访问。配套 PowerShell 辅助脚本：只读预检查、连接方式证明、防火墙定时回滚与锁定等，默认 -DryRun，改动需 -Uygula。用户把 AGENTS.md 交给 Claude Code/Codex/Cursor 等 agent，agent 按步骤执行并在 DURUM.md 记录证据，改动操作需用户逐步确认。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Tailscale + RustDesk/内置 RDP 的免开端口组网方案，Windows 10/11
- AGENTS.md 规则驱动 AI agent 分步执行，改动操作需用户确认
- PowerShell 辅助脚本：只读预检、连接直连/中继判定、防火墙定时回滚
- 两台设备的 agent 可经 Taildrop 互发消息与文件（köprü 桥接）

## 适用场景

- 非技术用户想安全访问家中 Windows 电脑
- 没有公网 IP 或不愿开路由器端口的远程办公
- 让 AI agent 代为执行网络配置并逐步审批

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L5: İki Windows bilgisayarı **modemde port açmadan**, sabit IP olmadan, güvenle uzaktan kullanmak için adım adım rehber 
> L6: Yazılımcı olmayanlar için yazıldı: rehberi kendi yapay zekâ ajanına (Claude Code, Cursor, Codex vb.) verirsin, ajan 

## 星数曲线

```mermaid
xychart-beta
    title "alexturkey/ozel-uzak-masaustu 星数(近 6 点)"
    x-axis ["2026-11-27", "2026-11-29", "2026-12-07", "2026-12-20", "2026-12-22", "2026-12-26"]
    y-axis "stars" 51 --> 58
    line [52, 53, 55, 56, 57, 57]
```

2026-11-27 52 → 2026-12-26 57（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `f5cc3ecddf98` · [字段定义](../../DATASET.md)*
