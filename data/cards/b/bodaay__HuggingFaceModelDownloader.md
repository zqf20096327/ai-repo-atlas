# bodaay/HuggingFaceModelDownloader

⭐ 1,266 · Go · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/bodaay/HuggingFaceModelDownloader) · 个人维护

**下载 HuggingFace 模型与数据集的 Go 命令行工具**

用 Go 编写的 HuggingFace Hub 模型与数据集下载工具：单文件最高 16 并发连接、最多 8 个文件同时下载、断点续传；提供 GGUF 交互式选择器（质量评级、RAM 估算）、按仓库类型自动识别的分析器、双存储模式（标准 HF 缓存或 --local-dir 平铺目录）、Web UI、镜像同步、HTTP/HTTPS/SOCKS5 代理支持与 HF_TOKEN 私有/gated 模型下载。安装方式为一条 curl 安装脚本、二进制、源码编译或 Docker。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单文件最高 16 并发连接、8 文件并发下载与断点续传
- GGUF 交互式选择器：质量星级、RAM 估算、多选下载
- 下载至标准 HuggingFace 缓存，transformers 等库可直接读取
- Web UI（进度/缓存浏览/镜像同步）与 SOCKS5 代理支持

## 适用场景

- 在企业防火墙/代理环境下下载模型仓库
- 按量化级别挑选并下载 GGUF 模型文件
- 在多台机器/NAS 之间同步模型缓存
- 为 llama.cpp、ollama 等工具导出平铺权重文件

## 场景标签

 · 领域:AI 基础设施/模型分发工具

## 证据(README 行号)

> L3: **The fastest, smartest way to download models from HuggingFace Hub**
> L12: **Parallel downloads** • **Smart GGUF analyzer** • **Python compatible** • **Full proxy support**

## 星数曲线

```mermaid
xychart-beta
    title "bodaay/HuggingFaceModelDownloader 星数(近 21 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 1227 --> 1269
    line [1230, 1232, 1234, 1236, 1239, 1242, 1243, 1246, 1249, 1251, 1252, 1253, 1254, 1252, 1256, 1257, 1260, 1264, 1265, 1266, 1266]
```

2026-12-02 1,230 → 2026-12-31 1,266（+36）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `0a32a03a762e` · [字段定义](../../DATASET.md)*
