# m1racle1217/miwifi-ssh-unlock

⭐ 28 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/m1racle1217/miwifi-ssh-unlock) · 个人维护 · 中文 README

**给小米路由器用户：官方固件解锁 SSH 并支持 Agent 自动执行**

面向小米官方固件（MiWiFi）路由器的 SSH 解锁脚本集：通过两条固件接口注入链（链 A/链 B）以 root 执行脚本开启 dropbear、设置 root 密码，并用 fw3 include 实现重启固化，无需降级或拆机。全流程非交互、以输出与退出码表达结果，README 提供 Agent 提示词模板与 AGENTS.md 手册，同时支持手动 git clone 后用 Python 运行。可选步骤包括关闭固件自动升级与安装 ShellCrash（mihomo）透明代理。仅适用于官方固件未被修补的版本，有设备损坏风险提示。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 两条固件注入链（链 A/链 B）以 root 解锁 dropbear SSH
- fw3 include 固化补丁，重启后 SSH 保留
- 非交互设计与退出码表达，适配 CLI Agent 自动执行
- 可选一键安装 ShellCrash+mihomo 透明代理与订阅自愈

## 适用场景

- 把仓库链接发给 AI Agent，让它自动解锁我的小米路由器 SSH
- 解锁后关闭固件自动升级以保住 SSH
- 在路由器上一键部署 Clash 透明代理并自动恢复失效订阅
- 手动按步骤解锁并还原官方状态

## 场景标签

 · 领域:网络设备/安全研究工具

## 证据(README 行号)

> L1: # miwifi-ssh-unlock — 小米路由器 SSH 解锁（Agent 友好，非交互）
> L4: **不用降级、不用拆机、不用网线、全流程非交互**，专为"把仓库链接丢给 AI Agent 让它自己干完"而整理。
> L24: ## 手动使用

## 星数曲线

```mermaid
xychart-beta
    title "m1racle1217/miwifi-ssh-unlock 星数(近 13 点)"
    x-axis ["2026-12-06", "2026-12-10", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 2 --> 30
    line [4, 5, 6, 7, 8, 12, 14, 15, 16, 18, 20, 24, 28]
```

2026-12-06 4 → 2026-12-28 28（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `fc79e257da0f` · [字段定义](../../DATASET.md)*
