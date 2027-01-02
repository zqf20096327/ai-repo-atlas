# arca-localhub/ARCA

⭐ 12 · Rust · MIT · 推送 2026-12-24 · [GitHub](https://github.com/arca-localhub/ARCA) · [官网](https://arca-localhub.github.io/ARCA/) · 组织维护

**给本地运行环境的离线 AI 模型/数据集/git 归档服务器**

单个 Rust 二进制（arcad），运行本地 HTTP 归档服务，用于离线管理 AI 模型、数据集与 git 仓库：支持规划、下载（含 Hugging Face 下载器）、导入、克隆，完成后以 manifest.json 与逐文件 SHA-256 的 lock 记录并校验完整性。公侧只读，提供目录、元数据、文档、文件下载与 HF 兼容端点、OCI /v2 registry；管理面经 localhost 或 admin token 隔离。LLM 仅生成建议提案，写入需代码校验与人工批准。本体不加载模型权重。Windows 提供免安装 zip，Linux/Raspberry Pi 提供 systemd 安装脚本，也可从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 单一可执行文件，无 Python/Node.js/数据库依赖
- manifest + SHA-256 lock 的完成契约与 verify 校验
- HF_ENDPOINT 兼容与 Ollama bundle 离线分发（OCI /v2）
- 公侧只读、管理面独立认证的双面架构

## 适用场景

- 在内网离线环境中集中存放并分发模型与数据集给多台 runner
- 对下载的模型文件做哈希级完整性核验与留档
- 为 Ollama runner 提供不走云端 registry 的本地拉取源

## 场景标签

 · 领域:AI 基础设施/模型资产管理

## 证据(README 行号)

> L17: **An offline archive for AI models, datasets, and git repositories.**
> L22: Arca is a single Rust binary that runs a local HTTP archive. It starts empty:
> L26: read the public side over HTTP and copy files to their own disks. Arca does not

## 星数曲线

```mermaid
xychart-beta
    title "arca-localhub/ARCA 星数(近 3 点)"
    x-axis ["2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 9 --> 13
    line [10, 12, 12]
```

2026-12-30 10 → 2027-01-02 12（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `b699c5bf45c1` · [字段定义](../../DATASET.md)*
