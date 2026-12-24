# sealad886/ollamautil

⭐ 19 · Python · GPL-3.0 · 推送 2026-12-12 · [GitHub](https://github.com/sealad886/ollamautil) · 个人维护

**Ollama 模型缓存管理 CLI：列出/迁移/切换内外部存储**

面向 Ollama 用户的命令行工具，用于管理 Ollama 模型缓存：列出已装模型及其存储位置，通过符号链接在内部与外部缓存目录间原子切换，以 SHA-256 校验、进度条与元数据保留方式在两处缓存间迁移模型文件，并支持从缓存删除模型以及向 Ollama.com 拉取/推送（个人仓库）模型。提供交互式菜单、doctor 配置检查与 JSON 输出。依赖环境变量指定内部/外部目录，Python 依赖 prettytable、tqdm、ollama。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 符号链接原子切换内部/外部缓存目录
- SHA-256 校验的模型迁移，保留元数据与 blob 处理
- 从 Ollama.com 拉取/推送模型（推送限个人仓库）
- doctor 命令校验配置，list/menu 支持 JSON 输出

## 适用场景

- 把 Ollama 大模型迁移到外部硬盘
- 在多个磁盘间切换模型缓存以管理存储空间
- 备份或清理本地 Ollama 模型文件

## 场景标签

 · 领域:开发工具/模型管理

## 证据(README 行号)

> L3: A command-line utility to manage the Ollama cache, making it easier to maintain and move Ollama models between diffe
> L102: - ollama - For interacting with Ollama API

## 星数曲线

```mermaid
xychart-beta
    title "sealad886/ollamautil 星数(近 2 点)"
    x-axis ["2026-11-25", "2026-12-24"]
    y-axis "stars" 18 --> 20
    line [19, 19]
```

2026-11-25 19 → 2026-12-24 19（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `338939ce4d71` · [字段定义](../../DATASET.md)*
