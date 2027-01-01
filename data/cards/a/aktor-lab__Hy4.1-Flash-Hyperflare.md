# aktor-lab/Hy4.1-Flash-Hyperflare

⭐ 4 · Shell · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/aktor-lab/Hy4.1-Flash-Hyperflare) · [官网](https://aktorlab.com) · 组织维护

**在 Blackwell GPU 上部署腾讯 Hy4.1-Flash 模型的服务化安装脚本与配置**

提供在单张 RTX PRO 6000 Blackwell 或 DGX Spark GB10 上服务 Tencent Hy4.1-flash 模型的安装脚本（install.sh）与启动配置。脚本从两个公开上游仓库构建引擎，下载 EXL3+DFly6 量化权重（约 85 GB）与四个 BF16 Engram 分片（约 127 GB），校验 SHA-256 后启动 OpenAI 兼容端点。默认启用 SigLIP2 视觉、FP8 KV 池、NVMe 磁盘前缀缓存与 DFly2.1 投机解码。限制：仅支持 sm_120/sm_121 Blackwell GPU 与本地 NVMe SSD，不支持 Pre-Blackwell 显卡与 16-32 GB 消费级显卡。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-24g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- install.sh 一键完成引擎构建、权重下载、校验与服务启动
- 单卡 78.97 GiB 常驻，Engram 表流式读取实现 0 B VRAM 占用
- 支持最高 1,048,576 token 上下文与 FP8 MLA KV
- 附两个 GPU 的资格认证收据（补丁摘要与树哈希）

## 适用场景

- 在 RTX PRO 6000 或 DGX Spark 上本地部署 Hy4.1-Flash 推理端点
- 需要长上下文（百万级 token）的 agentic 服务部署
- 对接 OpenAI 兼容 API 的编码助手工具链

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L9: # Hy4.1-Flash EXL3 on Hyperflare (v1.3.1)
> L13: Serve Tencent Hy4.1-flash on one RTX PRO 6000 Blackwell or DGX Spark GB10. Candidate B keeps the language backbone,
> L40: The installer checks the GPU, clones the public upstream engine and recipes bases, verifies each bundled patch dige

## 星数曲线

```mermaid
xychart-beta
    title "aktor-lab/Hy4.1-Flash-Hyperflare 星数(近 3 点)"
    x-axis ["2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-30 3 → 2027-01-01 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `f5f8f9275925` · [字段定义](../../DATASET.md)*
