# georgekhananaev/spark-clean

⭐ 53 · Swift · NOASSERTION · 推送 2026-12-27 · [GitHub](https://github.com/georgekhananaev/spark-clean) · [官网](https://github.com/georgekhananaev/spark-clean/releases) · 个人维护 · 中文 README

**面向开发者的 macOS 磁盘清理与存储分析应用**

原生 SwiftUI macOS 应用，集成缓存清理、存储分析、重复文件查找与应用卸载器。扫描 Xcode、node_modules、Docker、JetBrains、Homebrew 等开发者工具链产生的可重建缓存与残留文件，结果按风险分级（Safe/Review/Caution），默认移入废纸篓并支持一键恢复。无账号、无遥测，扫描与清理全部本地完成。通过 GitHub Releases 下载 DMG 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按 Safe/Review/Caution 三级风险标注清理类别，路径级删除限制
- 清理默认移入废纸篓，Shift+Cmd+Z 恢复最近一次清理
- 覆盖 Xcode、node_modules、Rust、Docker、Ollama 等开发者工具链
- 重复文件检测基于大小、文件头与 SHA-256 校验

## 适用场景

- 回收开发者机器上 Xcode 与 node_modules 等工具链占用的磁盘空间
- 测量 Docker 镜像与 Ollama 已装模型的可回收空间
- 卸载应用前逐项审查其偏好、缓存与支持数据
- 查找重复文件并保留其中一份

## 场景标签

 · 领域:macOS 系统工具/开发者工具

## 证据(README 行号)

> L12: **A review-first Mac cleaner and storage analyzer, built especially for developer machines.**
> L14: SparkClean is a native macOS disk cleaner that combines a cache cleaner, storage

## 星数曲线

```mermaid
xychart-beta
    title "georgekhananaev/spark-clean 星数(近 4 点)"
    x-axis ["2026-11-30", "2026-12-03", "2026-12-04", "2026-12-29"]
    y-axis "stars" 50 --> 54
    line [51, 52, 53, 53]
```

2026-11-30 51 → 2026-12-29 53（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `81cfc1b50d34` · [字段定义](../../DATASET.md)*
