# pirateface/pirateface_cli

⭐ 182 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/pirateface/pirateface_cli) · [官网](https://pirateface.co) · 个人维护

**通过 BitTorrent P2P 网络下载 Hugging Face 模型的 CLI 工具**

Python 编写的命令行工具，用 BitTorrent 协议从 Pirate Face 种子网络下载 Hugging Face 模型并写入 HF 缓存；提供 HF hook，使 transformers、diffusers、`hf download` 的请求改从 swarm 拉取。文件先对照 Hugging Face 的 SHA-256 校验，离线时对照 torrent 分片哈希；模型不在站点或节点停滞时回退到 HF 下载。支持断点续传、并行哈希、磁力索引镜像（pf index）与基于 DHT BEP 44 的模型指针发布/解析（pf keep）。需要 Python 3.12 或 3.13，依赖 uv 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- HF hook 使 transformers/diffusers/hf download 自动从 swarm 拉取
- SHA-256 与 torrent 分片双重校验，站点不可达时可回退 HF
- pf work 流式构建 torrent，支持并行哈希与检查点续传
- pf keep 基于 DHT（BEP 44）发布与解析模型磁力指针

## 适用场景

- 通过 P2P 网络下载 Hugging Face 模型
- 在 HF 不可达时从本地索引镜像恢复模型下载
- 为已下架模型在 DHT 上发布可寻址指针

## 场景标签

 · 领域:模型分发/开发者工具

## 证据(README 行号)

> L3: Downloads HF models over BitTorrent from Pirate Face seeders.
> L19: Anything that downloads through HF (transformers, diffusers, `hf download`) now pulls from the swarm. Files are che

## 星数曲线

```mermaid
xychart-beta
    title "pirateface/pirateface_cli 星数(近 11 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-25", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 11 --> 197
    line [26, 29, 31, 32, 35, 37, 40, 117, 160, 167, 182]
```

2026-11-19 26 → 2026-12-18 182（+156）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `b22d03d52c73` · [字段定义](../../DATASET.md)*
