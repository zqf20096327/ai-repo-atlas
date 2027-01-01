# bxybfy-hash/kurolace-memory-models

⭐ 30 · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/bxybfy-hash/kurolace-memory-models) · [官网](https://huggingface.co/kurolace) · 个人维护 · 中文 README

**为陪伴式 AI 长期记忆微调的中文端侧 embedding 与 reranker 模型套件**

提供一组 ONNX 格式的中文向量模型（bi-encoder 粗排，22.9–112.4 MiB INT8 / 195.8 MiB FP16）与 4 层交叉编码器迷你精排模型（23–26 MiB），针对陪伴式 AI 的长期记忆检索与多轮对话回忆场景微调，支持手机 CPU 离线推理。模型从 GitHub Releases、魔搭 ModelScope 与 HuggingFace 下载，附带基准报告 JSON、示例脚本 quickstart_v16.py 与三模式门控方案。v1.5.0 起改为个人非商用许可，商业授权另行提供，升级 v1.6 需重建向量索引。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- ONNX INT8/FP16 双精度模型包，附 SHA-256 校验
- 粗排+精排双阶段管线，端到端约 57.9 ms（桌面 4 线程 CPU）
- v1.6 单次前向同时输出 query_embedding 与 doc_embedding，保持 1× 向量索引
- 发布 20,000+ 样本跑分表与原始 JSON 报告

## 适用场景

- 给本地陪伴 AI 或聊天机器人搭离线记忆检索
- 手机端离线跑中文向量召回与精排
- 个人日记/聊天记录的语义搜索

## 场景标签

`Agent 记忆` `语义搜索` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L5: > **彻底摆脱云端向量库依赖，直接转为手机 CPU 本地硬跑**——这是一套专为**陪伴式 AI 长期记忆与历史对话联想**微调的中文端侧轻量模型系列（`22.9 MB` 极速/强化双小粗排 + `98–112.4 MiB` IN
> L7: *English TL;DR: Offline Chinese Bi-Encoder (`22.9 MB` small-v1/v1.1 · `98–112.4 MiB` INT8 / `194–196 MiB` FP16 base 
> L120: |模型名称|版本 / 角色定位|体积（ONNX / ZIP）|4 线程单句耗时|下载直链（GitHub Releases / 魔搭 / HuggingFace）|

## 星数曲线

```mermaid
xychart-beta
    title "bxybfy-hash/kurolace-memory-models 星数(近 15 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-30", "2027-01-01"]
    y-axis "stars" 1 --> 32
    line [3, 6, 15, 18, 19, 20, 21, 22, 24, 25, 26, 28, 29, 30, 30]
```

2026-12-07 3 → 2027-01-01 30（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `c2252b7d7f92` · [字段定义](../../DATASET.md)*
