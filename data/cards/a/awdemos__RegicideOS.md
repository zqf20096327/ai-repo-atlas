# awdemos/RegicideOS

⭐ 15 · HTML · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/awdemos/RegicideOS) · [官网](https://vibecodingagency.com/resources/white-papers/regicide-os/) · 个人维护

**基于 Gentoo/Btrfs/COSMIC 的不可变 Linux 发行版**

以 Gentoo stage4 为基底的不可变 Linux 发行版：只读 Btrfs 根文件系统、独立子卷存放状态数据，更新离线准备、校验后原子切换。仓库包含 Catalyst + Dagger 构建流水线（产出 stage4、SquashFS、QCOW2、live ISO）、Rust 编写的安装器与 Python 更新/回滚工具（regicide-update/regicide-rollback），另附 Rust 编写的 Btrfs 维护工具 BtrMind。系统组件尽可能用 Rust 实现。裸机安装未经验证，镜像认证仍在进行中。面向使用 Linux 桌面系统并自行构建镜像的用户。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | `idea` | |

## 能力要点

- 只读 Btrfs 根 + 子卷分离 + 原子更新切换
- Catalyst + Dagger 六阶段可缓存构建流水线
- SHA256 校验、分区前预检与回滚工具
- Gentoo 与 Arch（RegicideOSArch）双变体，含 WSL2 路径

## 适用场景

- 安装一个根文件系统只读、支持原子更新的 Linux 桌面发行版
- 在 QEMU/virt-manager 中启动测试 QCOW2 或 live ISO 镜像
- 从源码用容器化流水线复现构建发行版镜像

## 场景标签

 · 领域:操作系统/系统编程

## 证据(README 行号)

> L3: RegicideOS is an immutable Linux distribution built from a Gentoo stage4 base (a prebuilt Gentoo base system tarball
> L7: Rust
> L25: System components move to Rust where possible, and the repository also carries BtrMind, a small Btrfs maintenance a

## 星数曲线

```mermaid
xychart-beta
    title "awdemos/RegicideOS 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 14 --> 16
    line [15, 15]
```

2026-12-04 15 → 2027-01-02 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 low · 依据 README sha `2e9f883b49a1` · [字段定义](../../DATASET.md)*
