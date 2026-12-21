# JonasJoe233/rake-mac

⭐ 19 · Swift · MIT · 推送 2026-12-01 · [GitHub](https://github.com/JonasJoe233/rake-mac) · [官网](https://jonasjoe233.github.io/rake-mac/) · 个人维护 · 中文 README

**macOS 磁盘可视化清理工具：看清空间去向再确认删除**

Rake 将整块磁盘绘制成一张可视化地图，展示空间被谁占用，标记可安全清理的项（如缓存），用户勾选并核对精确清单后才会执行删除，未确认前不移动任何文件；iCloud 云盘、照片、钥匙串与备份被排除在外，非缓存项先移入废纸篓。提供 Rake.dmg（Apple 芯片与 Intel 通用）和终端安装脚本，支持 macOS 13+，可离线使用；未使用付费开发者证书签名，首次打开需手动放行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 整盘可视化地图展示空间占用
- 删除前展示精确清单并需用户确认
- iCloud 云盘、照片、钥匙串与备份永不动
- 支持 dmg 安装、终端脚本安装与源码构建

## 适用场景

- 排查 Mac 磁盘莫名被占满的原因
- 清理缓存并核实删除清单后释放空间
- 不想让未确认的删除操作直接执行

## 场景标签

 · 领域:系统工具/磁盘管理

## 证据(README 行号)

> L25: Rake draws your whole disk as one map, so you see what is taking the space.
> L26: It marks what is safe, shows the exact list, and moves nothing until you confirm.
> L22: - You asked your AI agent to clean up. It can't touch files outside its sandbox.

## 星数曲线

```mermaid
xychart-beta
    title "JonasJoe233/rake-mac 星数(近 8 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-26", "2026-11-29", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-21"]
    y-axis "stars" 12 --> 20
    line [13, 14, 15, 16, 17, 18, 19, 19]
```

2026-11-22 13 → 2026-12-21 19（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `ed4ba8994d99` · [字段定义](../../DATASET.md)*
