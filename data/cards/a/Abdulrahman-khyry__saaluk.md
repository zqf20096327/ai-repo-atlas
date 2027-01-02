# Abdulrahman-khyry/saaluk

⭐ 9 · Python · AGPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/Abdulrahman-khyry/saaluk) · [官网](https://saaluk.streamlit.app/) · 个人维护

**127.4M 参数从零训练的阿拉伯古典诗歌生成模型及工具包**

Sa'luk v2.5 是一个从零训练的 127.4M 参数 Llama 风格解码器语言模型，面向阿拉伯古典全标音诗歌生成，提供 36,864 词表的韵律感知分词器、覆盖 16 种格律的独立 arud 验证器（CPU 延迟约 1.0–1.5 ms/bayt）与分支式生成协议（采样+验证+重排）。代码与权重分离，权重托管在 Hugging Face。仓库明示语义理解是短板，生成结果不能当作事实或宗教依据使用，协议覆盖 10 种格律、12 种韵脚。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 独立 arud 韵律验证器覆盖 16 种格律，无需模型与 GPU 即可运行
- 分支式生成协议：采样+独立验证+重排，而非直接采信原始输出
- 兼容 Hugging Face transformers 的架构与三种变体权重（poetry/base/chat）
- ArudBench-OOD 400 项封存评测任务与分支搜索原始结果（SHA-256 锁定）

## 适用场景

- 按指定格律和韵脚生成古典阿拉伯语全标音诗句
- 独立校验一段阿拉伯诗句所属的格律与韵律结构
- 在此基础上继续训练小型阿拉伯语基础模型
- 复现或扩展 100 请求分支搜索格律实验

## 场景标签

`模型评测` `AI 写作` · 领域:评测与运维

## 证据(README 行号)

> L7: **Sa'luk v2.5** is a 127.4M-parameter Arabic classical poetry language model trained from scratch (`ArabicLLMForCaus
> L15: **Try it live: saaluk.streamlit.app** — poetry, chat, base completion and the standalone prosody verifier in one En
> L19: - **Semantics is the ceiling.** Sa'luk is good at form and style — vocalized Arabic, classical verse shape, sermon/

## 星数曲线

```mermaid
xychart-beta
    title "Abdulrahman-khyry/saaluk 星数(近 5 点)"
    x-axis ["2026-12-26", "2026-12-28", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 4 --> 10
    line [5, 7, 8, 9, 9]
```

2026-12-26 5 → 2027-01-02 9（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `0e36f4eca35f` · [字段定义](../../DATASET.md)*
