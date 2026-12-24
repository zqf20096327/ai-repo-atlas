# LunarWerxs/FastColabCopy

⭐ 34 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/LunarWerxs/FastColabCopy) · [官网](https://lunarwerx.com) · 组织维护

**Colab 中多线程并行拷贝 Google Drive 文件的 Python 脚本**

单文件 Python 脚本，在 Google Colab 环境中对 Google Drive（含 Shared drives）两个位置之间的大量小文件做多线程并行复制，README 称可较逐个复制快 10-50 倍。无需安装额外包，wget 下载后即可运行；支持自定义线程数、按大小过滤（--size-limit）、--sync 镜像同步与替换/删除参数。维护者为 LunarWerx Studios。适用范围限于 Colab 场景，且 --sync 在之后运行 rsync 会中断，镜像场景需改用 rsync 的 --delete。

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

- 单文件脚本，wget 下载即用，无需安装
- 多线程并行复制，线程数可调（建议 15-40）
- 支持 --size-limit 跳过大文件与 --sync 镜像文件夹
- 保留原目录结构

## 适用场景

- 在 Colab 中批量迁移 Google Drive 共享盘之间的小文件
- 整理数据集时镜像同步文件夹
- 按大小过滤，跳过百 MB 级大文件分开处理

## 场景标签

 · 领域:数据传输工具

## 证据(README 行号)

> L5: Copies lots of small files between Google Drive folders in Colab, 10 to 50 times faster than one at a time.
> L88: FastColabCopy is a Python script for parallel (multi-threading) copying of files between two locations. Currently d

## 星数曲线

```mermaid
xychart-beta
    title "LunarWerxs/FastColabCopy 星数(近 2 点)"
    x-axis ["2026-11-25", "2026-12-24"]
    y-axis "stars" 33 --> 35
    line [34, 34]
```

2026-11-25 34 → 2026-12-24 34（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `d0b028ac817b` · [字段定义](../../DATASET.md)*
