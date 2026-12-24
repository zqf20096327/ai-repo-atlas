# m1racle1217/miwifi-ssh-unlock

⭐ 18 · Python · MIT · 推送 2026-11-27 · [GitHub](https://github.com/m1racle1217/miwifi-ssh-unlock) · 个人维护 · 中文 README

**把仓库链接交给 AI Agent 即可解锁小米路由器 SSH 的工具集**

针对小米路由器官方固件（MiWiFi）的 SSH 解锁脚本集合：通过固件 LuCI 接口的两条注入链（链 A/B）以 root 执行脚本开启 dropbear、设置 root 密码，并用 fw3 include 实现重启后固化；提供探测（--check）、验证、关闭固件自动升级等步骤，全程非交互，结果以输出与退出码表达。工作流面向 CLI Agent 设计，也可手动执行；提供还原官方状态的卸载命令与 FAQ。实测覆盖 BE6500 Pro 等机型，固件被修补的版本不适用。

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

- unlock.py 一键解锁并设置 root 密码，--check 先探测可用注入链
- 重启固化（fw3 include）与可选关闭固件自动升级
- 可选一键安装 Clash 透明代理（ShellCrash + mihomo）
- 全流程非交互，每步以输出与退出码表达结果

## 适用场景

- 为自己的小米路由器在官方固件上开启 SSH
- 把仓库链接发给 CLI Agent 自动完成解锁与固化
- 解锁后安装 Clash 透明代理供局域网设备使用

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L1: # miwifi-ssh-unlock — 小米路由器 SSH 解锁（Agent 友好，非交互）
> L4: **不用降级、不用拆机、不用网线、全流程非交互**，专为"把仓库链接丢给 AI Agent 让它自己干完"而整理。
> L10: ## 怎么用（给 AI Agent 一句话）

## 星数曲线

```mermaid
xychart-beta
    title "m1racle1217/miwifi-ssh-unlock 星数(近 10 点)"
    x-axis ["2026-12-06", "2026-12-10", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 3 --> 19
    line [4, 5, 6, 7, 8, 12, 14, 15, 16, 18]
```

2026-12-06 4 → 2026-12-24 18（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `f983df41ad7a` · [字段定义](../../DATASET.md)*
