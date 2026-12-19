# voyage-ai/ilogs

⭐ 55 · Python · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/voyage-ai/ilogs) · [官网](https://blog.voyageai.com/2026/12/15/way-faster-lossless-compression-with-llms/) · 组织维护

**AI 日志压缩工具：更快地无损压缩海量 agent 日志**

面向 agent 日志的存储工具，当前聚焦第一步——压缩：利用语言模型实现文本日志的无损压缩，通过 GPU 加速比直接用 LLM 压缩快得多，支持跨机器运行与字节级一致的归档。提供命令行与 Python API 双入口，含 --long 高压缩比模式、逐帧 CRC32 校验、--verify 与 --doctor 一致性检查；二进制或极小输入回退到 xz。筛选（screening）与监控（monitoring）功能标注为即将推出。压缩实现基于 gptzip（Apache-2.0）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 基于语言模型的无损日志压缩，GPU/CPU 跨平台字节一致
- CLI 与 Python API 双入口，支持流式处理任意大小文件
- 逐帧 CRC32 校验，--verify/--doctor 保证归档可复现
- 二进制或极小输入自动回退 xz 压缩

## 适用场景

- 压缩海量的 agent 运行日志以降低存储成本
- 需要逐字节还原原始日志的归档场景
- 校验归档在目标机器上可精确复现

## 场景标签

 · 领域:AI 基础设施/日志工具

## 证据(README 行号)

> L7: We will soon be swamped with agent logs, like agent traces recording how swarms built our software or did something 
> L11: LLMs are great at compressing text but slow. ilogs makes that **way faster** (blog post) & makes it work across mac
> L50: # ⏳ Step 2 & 3 (Screening & Monitoring) coming soon!

## 星数曲线

```mermaid
xychart-beta
    title "voyage-ai/ilogs 星数(近 3 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 14 --> 58
    line [17, 47, 55]
```

2026-12-17 17 → 2026-12-19 55（+38）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `7b792e1f3483` · [字段定义](../../DATASET.md)*
