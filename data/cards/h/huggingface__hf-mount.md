# huggingface/hf-mount

⭐ 846 · Rust · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/huggingface/hf-mount) · 组织维护

**把 Hugging Face 仓库/桶挂载为本地文件系统，按需读取免下载**

通过 NFS 或 FUSE 将 Hugging Face Hub 仓库与 Buckets 暴露为本地文件系统，文件在首次读取时按需拉取，只有实际访问的字节走网络。支持只读挂载任意模型/数据集仓库，读写挂载 S3 风格 Bucket；提供 chunk/file 两种磁盘缓存、远程变更轮询与 SSE 实时跟随、advanced-writes 暂存写入等选项。后端为 Rust 编写，提供 Homebrew 安装、GitHub Releases 二进制与源码构建，覆盖 Linux x86_64/aarch64 与 macOS Apple Silicon，Windows 仅 NFS 后端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- NFS/FUSE 双后端：NFS 免 root 免内核扩展，FUSE 提供更紧的内核集成
- 懒加载按需读取，只拉取实际访问的字节，适合磁盘受限环境
- 支持 flock/fcntl 本地建议锁，兼容 Python filelock 与 huggingface_hub 缓存协调
- 提供 20 余项运行选项：缓存大小/模式、轮询间隔、读取预取、刷盘策略等

## 适用场景

- 不下载完整仓库就加载模型/数据集做训练或推理
- 用 ls/cat/grep 直接浏览仓库内容而不 clone
- 挂载 Bucket 存取训练 checkpoint、日志与 artifacts
- 给 Agent 提供基于文件系统（UNIX 管道）的数据访问方式

## 场景标签

 · 领域:ML 基础设施/存储挂载

## 证据(README 行号)

> L25: hf-mount exposes Hugging Face Buckets and Hub repos as a local filesystem via FUSE or NFS. Files are fetched lazily
> L31: Agentic storage: Agents don't require complex APIs or SDKs, they thrive on the filesystem: ls, cat, find, grep, and
> L97: - Read-heavy ML workloads (training, inference, evaluation)

## 星数曲线

```mermaid
xychart-beta
    title "huggingface/hf-mount 星数(近 15 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-12-02", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 828 --> 847
    line [830, 831, 830, 829, 831, 832, 834, 836, 838, 840, 842, 843, 844, 846, 846]
```

2026-11-27 830 → 2026-12-26 846（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `aa617e2fe921` · [字段定义](../../DATASET.md)*
