# sh4den/Montscan

⭐ 494 · Rust · MIT · 推送 2026-12-14 · [GitHub](https://github.com/sh4den/Montscan) · [官网](https://montscan.github.io) · 个人维护

**自托管扫描文档处理器：本地视觉模型自动命名归档**

自托管服务，通过网络扫描仪常用的 FTP/SFTP/SCP/SMB 协议或本地文件夹接收 PDF 扫描件，用本地 Ollama 视觉模型读取内容并生成带日期的描述性文件名，再投递到 WebDAV（Nextcloud/ownCloud）、SMB 共享或本地文件夹。命名全程本地运行，文档不发送第三方 AI 服务，无需 API key。Rust 实现的单二进制，运行时无外部程序与 C 库依赖；提供 Docker Compose 部署。README 声明项目仍在开发中，在 1000 份文档测试集上命名正确率 97.5%。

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

- 支持 FTP/SFTP/SCP/SMB 轮询与本地文件夹监视五种接收方式
- 本地 Ollama 视觉模型生成命名，文档不出本机
- 单二进制交付，PDF 渲染在进程内完成，运行时无外部依赖
- 支持投递 WebDAV（Nextcloud/ownCloud）、SMB 共享或本地目录

## 适用场景

- 让扫描仪扫描后文件自动以可读名称进入 Nextcloud 文档库
- 内网环境处理敏感文档，避免送往云端 AI 服务
- 将 SMB 共享中的扫描件批量重命名并整理到本地目录

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L26: **Montscan** receives scanned documents from your network scanner, reads them with a local Ollama vision model, giv
> L41: - Reads each document with an Ollama vision model and generates a dated, descriptive filename

## 星数曲线

```mermaid
xychart-beta
    title "sh4den/Montscan 星数(近 12 点)"
    x-axis ["2026-11-17", "2026-11-21", "2026-11-25", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 453 --> 496
    line [457, 456, 458, 457, 456, 457, 463, 464, 480, 485, 489, 493]
```

2026-11-17 457 → 2026-12-16 493（+36）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-27 · 置信度 high · 依据 README sha `4b5c02ec3996` · [字段定义](../../DATASET.md)*
