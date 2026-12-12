# LunarWerxs/FastColabCopy

⭐ 34 · Python · MIT · 推送 2026-12-09 · [GitHub](https://github.com/LunarWerxs/FastColabCopy) · [官网](https://lunarwerx.com) · 个人维护

**Google Colab 内多线程加速 Drive 文件拷贝的 Python 脚本**

FastColabCopy 是一个 Python3 脚本，用于在两个位置之间以多线程并行方式拷贝文件，当前面向通过 Google Colab 进行 Google Drive 到 Google Drive 的传输场景，在拷贝大量小文件时声称可实现 10-50 倍速度提升。支持 source/destination 参数及可选的 --delete、--sync、--replace、--thread、--size-limit 等选项，README 提供从 GitHub 下载或从 Google Drive 复制的两种导入方式，以及线程数与文件大小的最佳实践建议。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多线程并行拷贝，线程数可配置（如 --thread 20）
- 支持 --sync、--delete、--replace、--size-limit 等选项
- 提供大量小文件场景下的线程数最佳实践建议
- 可通过 wget 从 GitHub 或从 Google Drive 导入脚本

## 适用场景

- 在 Colab 中快速迁移大量小文件到另一个 Drive 位置
- 镜像/同步共享 Drive 之间的数据集
- 整理训练数据集时加速 Drive 内文件拷贝

## 场景标签

 · 领域:数据传输工具

## 证据(README 行号)

> L8:  Python3 script to transfer files in Google Colab 10-50x faster.
> L20: FastColabCopy is a Python script for parallel (multi-threading) copying of files between two locations. Currently d

## 星数曲线

```mermaid
xychart-beta
    title "LunarWerxs/FastColabCopy 星数(近 3 点)"
    x-axis ["2026-11-13", "2026-11-15", "2026-12-12"]
    y-axis "stars" 32 --> 35
    line [33, 34, 34]
```

2026-11-13 33 → 2026-12-12 34（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `9188421c5b1b` · [字段定义](../../DATASET.md)*
