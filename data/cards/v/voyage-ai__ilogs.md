# voyage-ai/ilogs

⭐ 67 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/voyage-ai/ilogs) · [官网](https://voyage-ai.github.io/ilogs/research) · 组织维护

**AI agent 日志的压缩、分类与检索工具库**

面向 AI agent 日志的处理工具包，分三步：第一步用语言模型加速日志的无损压缩（压缩比 12.7x，`--long` 达 14.6x），归档字节级可还原并带 CRC32 校验；第二步训练期使用 LLM、运行期为字典查找的快速文本分类器，预训练 9 个安全类别（钓鱼、提示注入等），支持自定义类别训练；第三步搜索功能标注为即将推出。需要 Python 3.11+ 与 C 编译器，支持 NVIDIA GPU、Apple Silicon GPU 或 CPU。项目自述仍处早期阶段。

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

- 无损压缩：GPU/Apple Silicon/CPU 产出字节相同的归档，--verify 与 --doctor 提供校验
- 运行时为字典查找的分类器：单 CPU 核约 100 MB/秒/类别
- 预训练 9 个安全类别分类器（约 30 MB/个），可训练自定义分类并保存为 safetensors
- 内置研究子项目：congruent decoding、Hutter Prize、FM-index 语料检索

## 适用场景

- 压缩大量 agent trace 日志并跨机器还原
- 对消息文本批量标记钓鱼、提示注入等安全风险行
- 训练自定义类别的快速文本分类器

## 场景标签

 · 领域:AI 基础设施/日志处理

## 证据(README 行号)

> L9: We will soon be swamped with agent logs, like agent traces recording how swarms built our software or did something 
> L17: Needs Python 3.11+ and a C compiler, on Linux or macOS. Runs on an NVIDIA GPU (about 12 GB free), an Apple-silicon 
> L44: # Step 2: Classification

## 星数曲线

```mermaid
xychart-beta
    title "voyage-ai/ilogs 星数(近 7 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 12 --> 72
    line [17, 47, 55, 59, 62, 67, 67]
```

2026-12-17 17 → 2026-12-23 67（+50）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `9ba1f635568a` · [字段定义](../../DATASET.md)*
