# Touka404x/KernBox

⭐ 8 · Go · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/Touka404x/KernBox) · 个人维护 · 中文 README

**给已 Root 安卓机提供内核级 Work Profile 零漏流隔离沙盒**

在 Android 原生 Work Profile 边界实施内核级 Fail-Closed TProxy 隔离，将一台 Root 手机分为 User 0 日常空间与 User 10 独立洁净工作空间。核心机制包括物理零网络栈守护进程（CI 门禁禁止链接网络库）、Zero-STL Zygisk 隐身、cgroup v2 热冻结，以及随发布产出的 30 个按系统/内核/Root 管理器划分的 ARM64 变体包。特色是内置 AGENTS.md/SKILL.md，可由 AI Coding Agent 通过 ADB 自动完成选包、刷入与 12 项验收；要求 Android 12+ ARM64 与 KernelSU/Magisk/APatch。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内核级 Fail-Closed TProxy（TCP+UDP :1537）与 iptables 原子阻断
- CI 门禁强制守护进程二进制无法发起外网请求，总占用约 4.58 MiB
- 内置 AGENTS.md/CLAUDE.md/SKILL.md，AI Agent 可自动执行安装与验收
- 30 变体矩阵（5 系统 × 2 内核档 × 4 Root 管理器）与 Per-Variant OTA

## 适用场景

- 在一台 Root 主力机上隔离运行海外服务与独立 Google 生态
- 检测现有 Shelter/Insular + VPN 方案的网络泄漏痕迹
- 通过 AI Coding Agent 自动完成沙盒安装与 TProxy 对接

## 场景标签

 · 领域:移动安全/系统工具

## 证据(README 行号)

> L29: **KernBox 在 Android 原生 Work Profile（如 User 10）边界实施内核级强隔离**，让一台手机同时拥有 **User 0 日常主空间** 与 **User 10 独立洁净工作空间**，且具备三项硬
> L32: - **原生 AI-Agent 交付（零手工复制 Prompt）**：仓库内置 `AGENTS.md`、`CLAUDE.md` 与便携技能 `skills/kernbox-operator/SKILL.md`。克隆仓库连上 ADB

## 星数曲线

```mermaid
xychart-beta
    title "Touka404x/KernBox 星数(近 5 点)"
    x-axis ["2026-12-06", "2026-12-07", "2026-12-17", "2026-12-23", "2026-12-24"]
    y-axis "stars" 4 --> 9
    line [5, 6, 7, 8, 8]
```

2026-12-06 5 → 2026-12-24 8（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `f1f63be0a7fb` · [字段定义](../../DATASET.md)*
