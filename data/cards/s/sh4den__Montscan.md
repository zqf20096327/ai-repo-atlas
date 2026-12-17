# sh4den/Montscan

⭐ 494 · Rust · MIT · 推送 2026-12-14 · [GitHub](https://github.com/sh4den/Montscan) · [官网](https://montscan.github.io) · 个人维护

**自托管扫描文档处理器：本地视觉模型自动命名归档扫描件**

自托管服务，从网络扫描仪接收 PDF 扫描件（内置 FTP/SFTP/SCP 服务器、SMB 共享轮询、本地文件夹监视五种入口），用本地 Ollama 视觉模型读取文档内容并生成带日期的描述性文件名，再投递到 WebDAV（Nextcloud、ownCloud）、SMB 共享或本地文件夹。Rust 编写，2.0.0 为 Go 版本的重写，运行时无需外部程序或 C 库，PDF 渲染在进程内完成。需自备 Ollama 与视觉模型；作者自述仍处活跃开发中、未完全达到生产可用，并给出 1000 份文档测试集中 97.5% 正确命名的数字。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 五种接收入口：FTP、SFTP、SCP、SMB 轮询、本地文件夹监视
- 本地 Ollama 视觉模型生成日期化描述文件名，无需 API key，文档不出本机
- 投递至 WebDAV（Nextcloud/ownCloud）、SMB/CIFS 或本地文件夹
- 单一 Rust 二进制 + Docker Compose，运行时无外部依赖

## 适用场景

- 让网络扫描仪直接把扫描件按内容命名并存进 Nextcloud
- 扫描仪只支持 FTP/SMB 时无需额外软件接入
- 本地处理扫描件，避免文档送往第三方 AI 服务

## 场景标签

 · 领域:文档管理/自托管工具

## 证据(README 行号)

> L26: **Montscan** receives scanned documents from your network scanner, reads them with a local Ollama vision model, giv
> L41: - Reads each document with an Ollama vision model and generates a dated, descriptive filename

## 星数曲线

```mermaid
xychart-beta
    title "sh4den/Montscan 星数(近 13 点)"
    x-axis ["2026-11-18", "2026-11-21", "2026-11-25", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 453 --> 497
    line [457, 456, 458, 457, 456, 457, 463, 464, 480, 485, 489, 493, 494]
```

2026-11-18 457 → 2026-12-17 494（+37）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `f4041aca7ba0` · [字段定义](../../DATASET.md)*
