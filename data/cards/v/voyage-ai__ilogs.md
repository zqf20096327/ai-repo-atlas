# voyage-ai/ilogs

⭐ 71 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/voyage-ai/ilogs) · [官网](https://voyage-ai.github.io/ilogs/research) · 组织维护

**面向开发者的 AI agent 日志压缩、分类与搜索工具包**

voyage-ai 开发的 Python 工具包，分三步处理大规模 agent 日志：压缩环节用语言模型加算术编码思路实现更快的压缩（默认约 12.7x，--long 约 14.6x），归档跨机器字节一致并带 CRC32 校验；分类环节在训练期使用 LLM、运行时退化为词典查找，预置 9 个安全类别（钓鱼、提示注入等），支持自定义类别训练；搜索环节仍在早期。需 Python 3.11+ 与 C 编译器，支持 Linux/macOS，模型首次使用时从 Hugging Face 下载。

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

- LLM 驱动的无损日志压缩，GPU/Apple 芯片/CPU 三种后端产出字节一致的归档
- 运行时为词典查找的快速文本分类，单核每类约 100 MB/秒，预置 9 个安全类别
- 支持从文本与标签列表训练自定义分类器并保存为 safetensors
- 自检工具：--verify 解码校验、--doctor 验证机器复现归档

## 适用场景

- 安全审计前压缩留存海量 agent 日志
- 按钓鱼、提示注入等安全类别批量筛查 agent 日志
- 训练针对自有日志类别的轻量分类器

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L9: We will soon be swamped with agent logs, like agent traces recording how swarms built our software or did something 
> L46: Flagging text (ex. phishing or prompt injection) needs a classifier cheap enough to run over every byte. ilogs make

## 星数曲线

```mermaid
xychart-beta
    title "voyage-ai/ilogs 星数(近 8 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25"]
    y-axis "stars" 12 --> 76
    line [17, 47, 55, 59, 62, 67, 68, 71]
```

2026-12-17 17 → 2026-12-25 71（+54）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `d1fbd49fe122` · [字段定义](../../DATASET.md)*
