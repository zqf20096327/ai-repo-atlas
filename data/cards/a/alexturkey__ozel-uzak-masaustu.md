# alexturkey/ozel-uzak-masaustu

⭐ 55 · PowerShell · MIT · 推送 2026-11-23 · [GitHub](https://github.com/alexturkey/ozel-uzak-masaustu) · 个人维护

**面向非程序员、由 AI 代理逐步执行的远程桌面搭建教程（Tailscale+RustDesk）**

一份土耳其语图文教程加 PowerShell 辅助脚本集合，教用户在不开放路由器端口、无固定 IP 的情况下，通过 Tailscale 组网并在其上运行 Windows Pro 内置远程桌面或 RustDesk，实现自有设备间的远程访问。写作对象为非软件开发者：用户把 AGENTS.md 交给 AI 代理（Claude Code/Codex/Cursor），代理按步骤执行且修改性操作需用户逐项确认，每步在 DURUM.md 记录证据。附防火墙自动回滚、只读预检查脚本与实测数据。仅覆盖 Windows 10/11。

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

- AGENTS.md 驱动的分步 AI 代理执行流程，修改性操作需用户确认
- kontrol.ps1 只读预检查：系统版本、服务、网络状态
- 防火墙变更自带 N 分钟后自动回滚的安全网脚本
- RustDesk/RDP 端口限定为仅经 Tailscale 访问的锁定脚本

## 适用场景

- 无公网 IP、不开端口的情况下从外部访问家中电脑
- 让 AI 代理代为完成远程桌面组网配置
- Windows Home 设备用 RustDesk 走 Tailscale 内网直连

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L3: **Tailscale + RustDesk ile port açmadan, kendi cihazların arasında özel uzak masaüstü. Yapay zekâ ajanınla adım adım
> L6: Yazılımcı olmayanlar için yazıldı: rehberi kendi yapay zekâ ajanına (Claude Code, Cursor, Codex vb.) verirsin, ajan 

## 星数曲线

```mermaid
xychart-beta
    title "alexturkey/ozel-uzak-masaustu 星数(近 13 点)"
    x-axis ["2026-11-11", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-29", "2026-12-07", "2026-12-08"]
    y-axis "stars" 14 --> 58
    line [17, 26, 27, 28, 33, 35, 44, 46, 50, 52, 53, 55, 55]
```

2026-11-11 17 → 2026-12-08 55（+38）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `3ad2e9e7c0b7` · [字段定义](../../DATASET.md)*
