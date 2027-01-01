# voyage-ai/ilogs

⭐ 73 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/voyage-ai/ilogs) · [官网](https://voyage-ai.github.io/ilogs/research) · 组织维护

**面向 AI/agent 日志的压缩、分类与搜索工具包**

voya​ge-ai 维护的 Python 包，分三步处理大规模 agent 日志：基于 LLM 与算术编码思想的无损压缩（pip 安装后一条命令压缩/还原，跨机器字节一致）；文本分类（运行时仅词典查找，单 CPU 核约每秒 100MB，内置 9 类安全预训练分类器并支持自训练）；搜索仍处早期阶段。压缩需 Python 3.11+ 与 C 编译器，可在 NVIDIA GPU（约 12GB）、Apple Silicon 或 CPU 运行；分类仅需 CPU。项目自述处于早期。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 无损压缩：压缩/解压命令行与 Python API，归档跨机器字节一致，含 CRC32 校验与 --verify/--doctor 检查
- 分类运行时为词典查找，单 CPU 核约每秒 100MB/类，内置 9 类安全分类器并支持自定义训练
- 文本与二进制输入均支持，非文本回退到 xz
- 附带 FM-index 语料搜索等研究子项目

## 适用场景

- 压缩归档海量 agent 日志以备后续安全审计
- 批量筛查日志中的 prompt 注入、钓鱼等安全风险文本
- 训练自有类别的日志分类器并在多机部署

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L9: We will soon be swamped with agent logs, like agent traces recording how swarms built our software or did something 
> L46: Flagging text (ex. phishing or prompt injection) needs a classifier cheap enough to run over every byte. ilogs make
> L56: ilogs classify messages.txt                   # prints the flagged lines, for 9 safety categories

## 星数曲线

```mermaid
xychart-beta
    title "voyage-ai/ilogs 星数(近 11 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-31", "2027-01-01"]
    y-axis "stars" 12 --> 78
    line [17, 47, 55, 59, 62, 67, 68, 71, 72, 73, 73]
```

2026-12-17 17 → 2027-01-01 73（+56）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `633358fcc0ba` · [字段定义](../../DATASET.md)*
