# vezlin1/antigravity-bypass-russia

⭐ 659 · Rust · MIT · 推送 2026-12-18 · [GitHub](https://github.com/vezlin1/antigravity-bypass-russia) · 个人维护

**为俄罗斯用户解除 Google Antigravity/Gemini 区域封锁的桌面工具**

Rust 编写的桌面工具，通过本地 DNS 中继（SmartDNS/NRPT）与二进制补丁移除 Google Antigravity、Gemini、Antigravity IDE 及 VS Code/Cursor/Windsurf 扩展中的 «User is ineligible» 与 «Location not supported» 错误，无需 VPN。交互式菜单提供一键开启/关闭、连接检测、诊断文件导出与回滚恢复。提供 Windows/macOS/Linux 预编译产物，也可从源码构建；MIT 许可，声明仅用于研究与教育目的。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- SmartDNS NRPT + 本地二进制补丁两种机制移除地区限制，无需 VPN
- 交互式菜单：一键开启/关闭、连接检测、诊断导出、回滚恢复
- Windows/macOS/Linux 预编译二进制，另支持 Rust 源码构建与 .deb/PKGBUILD 打包

## 适用场景

- 在俄罗斯网络下使用 Google Antigravity IDE 与 Gemini 网页版
- 升级 Antigravity 后重新打补丁（菜单项 2）
- 导出诊断文件排查连接与账号错误

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L23: Утилита убирает ошибки **«User is ineligible»** и **«Location not supported»** в
> L27: Работает без VPN: всё настраивается одной кнопкой и так же одной кнопкой
> L185: Через локальный DNS-релей идут только запросы к серверам Google AI, а проверка
> L186: страны в Antigravity снимается локальным патчем. Всё работает на вашем компьютере.

## 星数曲线

```mermaid
xychart-beta
    title "vezlin1/antigravity-bypass-russia 星数(近 26 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 169 --> 703
    line [213, 218, 217, 237, 291, 339, 368, 384, 403, 434, 452, 463, 472, 486, 504, 538, 556, 572, 587, 607, 623, 628, 641, 644, 652, 659]
```

2026-11-22 213 → 2026-12-21 659（+446）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `9f24c35d5f68` · [字段定义](../../DATASET.md)*
