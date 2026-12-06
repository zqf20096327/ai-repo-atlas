# Dami-wq-k03/nano-lmcache

⭐ 46 · Python · MIT · 推送 2026-11-30 · [GitHub](https://github.com/Dami-wq-k03/nano-lmcache) · 个人维护 · 中文 README

**教学级 KV 缓存复用实现：分步讲解前缀缓存原理**

以小而可读的 Python 模块逐步实现 LMCache 式的 KV 缓存复用：从无依赖的字符串前缀缓存演示，到 Hugging Face 真实张量、CPU offload、INT8 压缩，再到 nano-vLLM 外置 KV 与重启恢复。面向希望通过可运行示例、正确性测试和实测报告学习前缀缓存、分块键、分层存储与淘汰策略的开发者；核心包零运行时依赖，引擎路径需 Linux、NVIDIA GPU 与本地模型权重，明确声明不追求生产性能与 LMCache API 兼容。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 前缀感知分块键与命中即停的增量计算
- 内存/磁盘/分层存储与 leaf-only LRU/LFU 淘汰策略
- HTML 缓存路径可视化：前缀树、命中/淘汰/晋升事件回放
- nano-vLLM 外置 KV 存取与重启后 KV 块恢复

## 适用场景

- 按学习路径分步理解前缀缓存的实现原理
- 复现 TTFT、重启恢复、INT8 压缩等实测实验
- 调试时可视化缓存命中与淘汰决策过程
- 对接 vLLM 0.33.0 连接器研究外置 KV 复用

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L14: The goal is to explain each principle with as little code as practical,
> L150: This is a teaching implementation for understanding LMCache-style systems.

## 星数曲线

```mermaid
xychart-beta
    title "Dami-wq-k03/nano-lmcache 星数(近 10 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-11", "2026-11-14", "2026-11-15", "2026-11-18", "2026-11-22", "2026-11-26", "2026-11-30", "2026-12-06"]
    y-axis "stars" 21 --> 48
    line [23, 26, 28, 30, 42, 43, 44, 45, 46, 46]
```

2026-11-06 23 → 2026-12-06 46（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `82a9bb90fafc` · [字段定义](../../DATASET.md)*
