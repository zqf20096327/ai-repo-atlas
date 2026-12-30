# bashrusakh/hfdesk

⭐ 13 · Go · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/bashrusakh/hfdesk) · [官网](https://github.com/bashrusakh/hfdesk/releases) · 个人维护

**自托管 Web 界面：搜索、分析、下载与管理 Hugging Face 模型**

单个 Go 二进制实现的自托管 Web 仪表盘，内嵌 UI，本地运行并将下载存于自有磁盘。功能覆盖 Hub 搜索与模型卡浏览、GGUF 量化识别与内存估算、断点续传的多连接下载队列、本地缓存浏览与按量化粒度删除、向 NAS/USB 的镜像同步，以及作业历史记录。支持 Docker、systemd/launchd/Windows 服务与托盘桌面应用。无内置认证，默认绑定 0.0.0.0:8080，需防火墙或反代保护。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- GGUF 量化分析：识别量化类型、分组分片、估算体积与内存、给出推荐
- 断点续传下载：并行连接、重试、校验、限速与并发任务队列
- 缓存管理：浏览 HF 缓存与本地模型目录，保护共享 blob
- 镜像同步：与 NAS/USB/其他目录双向推送拉取缺失文件

## 适用场景

- 批量下载 Hugging Face 模型到本地磁盘并断点续传
- 下载前分析 GGUF 量化版本对应的内存占用
- 管理本地 HF 缓存并清理不需要的仓库或量化文件
- 将模型库镜像同步到 NAS 或移动硬盘

## 场景标签

 · 领域:LLM 基础设施/模型下载与管理工具

## 证据(README 行号)

> L7: **A self-hosted web dashboard for finding, analyzing, downloading, and managing Hugging Face models and datasets.**
> L9: HFDesk is a single Go binary with the web UI embedded. It runs locally, stores downloads on your own disks, and can 
> L80: Search Hugging Face models and datasets, inspect repository files and README content, and browse discussions and pu

## 星数曲线

```mermaid
xychart-beta
    title "bashrusakh/hfdesk 星数(近 5 点)"
    x-axis ["2026-12-01", "2026-12-10", "2026-12-17", "2026-12-22", "2026-12-30"]
    y-axis "stars" 9 --> 14
    line [10, 11, 12, 13, 13]
```

2026-12-01 10 → 2026-12-30 13（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `b319c3ff1207` · [字段定义](../../DATASET.md)*
