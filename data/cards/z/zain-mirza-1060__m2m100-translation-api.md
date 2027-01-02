# zain-mirza-1060/m2m100-translation-api

⭐ 14 · Python · MIT · 推送 2026-11-29 · [GitHub](https://github.com/zain-mirza-1060/m2m100-translation-api) · 个人维护

**以 API 服务形式提供 M2M100 多语言神经机器翻译**

将 Facebook M2M100-418M 翻译模型封装为 FastAPI 微服务，提供单条与批量翻译端点，支持约 100 种语言直接互译。围绕模型实现线程安全 LRU 缓存、滑动窗口限流（默认 60 次/分钟）、按段落/句子切分长文本的并行翻译。通过 DEVICE 变量或 CUDA 检测自动选择 GPU/CPU（GPU 使用 fp16），分词器文件内置仓库中，可离线加载本地模型权重；提供 GPU/CPU 两套 Docker 镜像与硬件检测构建脚本。需自行放置模型权重文件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单条/批量翻译端点，支持约 100 种语言直接互译
- 线程安全 LRU 缓存与限流中间件（429 响应、/stats 统计）
- 长文本按段落/句子切分，线程池或 asyncio 并行翻译
- GPU/CPU 自动选择与硬件检测 Docker 构建脚本

## 适用场景

- 为应用部署一个自托管的多语言翻译 API
- 离线环境下运行翻译服务（本地打包模型文件）
- 需要批量翻译长文本并利用缓存降低重复请求成本

## 场景标签

 · 领域:自然语言处理/机器翻译

## 证据(README 行号)

> L15: This project wraps Facebook's M2M100-418M multilingual neural machine translation model in a FastAPI service. It ex
> L17: Around the model sit the pieces a real inference service needs: a thread-safe LRU cache, a sliding-window rate limi
> L21: **Translation API**

## 星数曲线

```mermaid
xychart-beta
    title "zain-mirza-1060/m2m100-translation-api 星数(近 4 点)"
    x-axis ["2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 10 --> 15
    line [11, 13, 14, 14]
```

2026-12-30 11 → 2027-01-02 14（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `c10b3803e9f4` · [字段定义](../../DATASET.md)*
