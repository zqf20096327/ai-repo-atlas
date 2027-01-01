# huggingface/hf-mount

⭐ 846 · Rust · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/huggingface/hf-mount) · 组织维护

**将 Hugging Face 仓库与 Bucket 挂载为本地文件系统，按需读取免下载**

由 Hugging Face 出品的命令行工具，通过 NFS 或 FUSE 后端把 Hub 上的模型/数据集仓库和 Bucket 对象存储暴露为本地目录，文件在首次读取时按需拉取，只传输实际访问的字节。支持只读挂载仓库与读写挂载 Bucket，提供 launchd 守护进程、前台模式、缓存控制与一致性选项。仓库明确了适用边界：不支持多写者、强一致性与延迟敏感的随机 I/O，默认流式模式下不适合用文本编辑器编辑文件。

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

- NFS 后端免 root、无内核扩展，跨 Linux/macOS/Windows 可用
- 文件惰性拉取，仅实际读取的字节走网络
- Bucket 读写挂载支持 SSE 实时跟进与轮询两种变更同步方式
- 单一挂载内支持本地 advisory 文件锁（filelock/huggingface_hub 缓存协调）

## 适用场景

- 不下载完整仓库直接加载模型或数据集训练/推理
- 用 ls/cat/grep 浏览仓库内容而不 clone
- 磁盘空间受限环境下访问大型模型文件
- 让 Agent 通过 UNIX 文件接口直接读取 Hub 数据

## 场景标签

 · 领域:ML 基础设施/数据访问

## 证据(README 行号)

> L5: Mount Hugging Face Buckets and repos as local filesystems. No download, no copy, no waiting.
> L25: hf-mount exposes Hugging Face Buckets and Hub repos as a local filesystem via FUSE or NFS. Files are fetched lazily
> L27: Two backends are available:

## 星数曲线

```mermaid
xychart-beta
    title "huggingface/hf-mount 星数(近 15 点)"
    x-axis ["2026-12-02", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 828 --> 847
    line [830, 829, 831, 832, 834, 836, 838, 840, 842, 843, 844, 846, 845, 846, 846]
```

2026-12-02 830 → 2027-01-01 846（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `68781d3e83f6` · [字段定义](../../DATASET.md)*
