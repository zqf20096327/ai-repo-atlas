# kaykavous-ai/tesla-p40-dell-precision-5820

⭐ 11 · Python · MIT · 推送 2026-10-02 · [GitHub](https://github.com/kaykavous-ai/tesla-p40-dell-precision-5820) · 个人维护

**Dell 5820 上 Tesla P40 无法 POST 的根因分析与免刷写 UEFI 修复指南**

一篇技术文档仓库：记录 Tesla P40/P100/V100 这类 64-bit BAR 显卡在 Dell Precision 5820/7820/7920 上反复断电重启、无法 POST 的根因——固件的 MMIOH 窗口出厂为零尺寸，BAR1 无法分配；给出通过 UEFI Shell 修改 NVRAM 变量 SocketCommonRcConfig 两个 16-bit 字段的免刷写修复步骤，并附 startup.nsh 脚本、make-payload.py 校验工具与实测前后的变量 dump。面向在这类工作站上安装数据中心显卡自行排障的用户。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 定位根因：SocketCommonRcConfig 中 MmiohBase/MmiohSize 为零导致 BAR1 无法放置
- 免 BIOS 刷写：UEFI Shell 下 setvar 改四个字节，撤销方式为 CMOS 清除
- make-payload.py 提供 CRC32 校验、布局指纹检查与长度拒绝等安全门槛
- 附 5820 修复前后变量 dump（115 字节布局）与实测结果

## 适用场景

- 我的 Precision 5820 插 Tesla P40 反复断电无法开机，按此修复
- 在 7820/7920 上给大 BAR 数据中心显卡分配 MMIOH 窗口
- 修改前用脚本校验自己机器的 NVRAM 变量布局，避免照搬他人字节

## 场景标签

 · 领域:硬件/固件排障文档

## 证据(README 行号)

> L1: # NVIDIA Tesla P40 in a Dell Precision 5820 Tower: why it won't POST, and the fix (no BIOS flash)
> L3: **TL;DR.** A Tesla P40 (or P100, V100, or any card with a large 64-bit BAR) makes a Dell Precision 5820/7820/7920 po
> L100: ## Files in this repository

## 星数曲线

```mermaid
xychart-beta
    title "kaykavous-ai/tesla-p40-dell-precision-5820 星数(近 9 点)"
    x-axis ["2026-10-23", "2026-10-25", "2026-10-28", "2026-10-29", "2026-11-06", "2026-11-08", "2026-11-30", "2026-12-02", "2026-12-07"]
    y-axis "stars" 2 --> 12
    line [3, 4, 5, 6, 4, 7, 10, 11, 11]
```

2026-10-23 3 → 2026-12-07 11（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `6179922ffaa9` · [字段定义](../../DATASET.md)*
