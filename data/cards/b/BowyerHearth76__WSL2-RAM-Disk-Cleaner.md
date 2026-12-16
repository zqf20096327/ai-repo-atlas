# BowyerHearth76/WSL2-RAM-Disk-Cleaner

⭐ 60 · 推送 2026-12-11 · [GitHub](https://github.com/BowyerHearth76/WSL2-RAM-Disk-Cleaner) · 个人维护

**给 Windows 开发者压缩 WSL2 虚拟磁盘并释放占用内存**

面向使用 WSL2 的 Windows 用户的系统实用工具：WSL2 虚拟磁盘（ext4.vhdx）只增不减，删除文件后空间不回收；本工具执行磁盘压缩（diskpart 式收缩）并释放被 Vmmem 虚拟化进程占用的未使用内存。提供 releases 页下载的二进制发行形式，声明自动处理 WSL 实例的标准关机与优化流程，配置要求少。README 提供免费 7 天密钥，提示存在注册/授权机制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 压缩 WSL2 虚拟磁盘（.vhdx）回收存储空间
- 释放被 Vmmem 进程占用的未使用 RAM
- 自动处理 WSL 实例关机与优化流程
- 通过 GitHub Releases 提供下载

## 适用场景

- WSL2 长期使用后 vhdx 虚拟磁盘膨胀、想回收磁盘空间
- Windows 内存被 Vmmem 占用过高时释放内存
- 给使用 Docker/WSL2 开发环境的机器做定期维护

## 场景标签

 · 领域:系统工具/开发环境维护

## 证据(README 行号)

> L11: **WSL2-RAM-Disk-Cleaner** is a lightweight and efficient utility designed to optimize your system's performance by 
> L17: - **Disk Compaction:** Shrinks WSL2 virtual disks (`.vhdx`) to their actual size, reclaiming valuable storage space
> L18: - **RAM Optimization:** Frees up unused memory locked by the WSL2 VM (`Vmmem`), improving overall host system respo

## 星数曲线

```mermaid
xychart-beta
    title "BowyerHearth76/WSL2-RAM-Disk-Cleaner 星数(近 3 点)"
    x-axis ["2026-12-13", "2026-12-14", "2026-12-16"]
    y-axis "stars" 59 --> 67
    line [66, 65, 60]
```

2026-12-13 66 → 2026-12-16 60（-6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 mid · 依据 README sha `62bfa2093d94` · [字段定义](../../DATASET.md)*
