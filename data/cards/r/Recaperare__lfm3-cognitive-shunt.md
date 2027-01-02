# Recaperare/lfm3-cognitive-shunt

⭐ 4 · Python · 推送 2026-12-12 · [GitHub](https://github.com/Recaperare/lfm3-cognitive-shunt) · 个人维护

**16GB 单卡的本地多模态语音助手：Talker/Reasoner 双模型架构**

一个 100% 本地运行的隐私优先多模态语音/视觉/RAG 助手，面向拥有单张 16GB 消费级 GPU 的用户。采用认知分流架构：LFM3-Omni-2B 负责语音/视觉感知与 24kHz TTS 输出，Gemma 4 12B QAT 在隔离的 llama-server.exe 进程中负责推理与工具调用。附带混合 SQLite FTS5 + 向量检索的加密数据保险库、语音生物特征记录、气隙研究采集（Airlock）工作流与 BitLocker 备份脚本。运行依赖 Windows、CUDA、本地 CA 证书与加密 V: 盘挂载。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- LFM3-Omni-2B 感知 + Gemma 4 12B 推理的解耦双模型架构
- SQLite FTS5 + int8 CPU 向量 RRF 检索的加密本地数据保险库
- 16K 上下文与 MTP 投机解码（~58-107 tok/s）
- Airlock 气隙研究采集与 BitLocker USB 镜像备份

## 适用场景

- 在 16GB 单卡上跑完全离线的语音对话助手
- 本地索引和检索图片/视频/文档等私人资料
- 断网环境下采集 RSS/YouTube/公版书并审阅入库
- 记录语音副语言生物特征基线

## 场景标签

`语音 Agent` `RAG` `多模态` `文档问答` · 领域:对话与助手

## 证据(README 行号)

> L3: A 100% local, air-gap-ready, privacy-first multimodal voice, vision, and hybrid RAG assistant built for a single 16 
> L7: - **Sensory I/O & Talker (`:8082`, LAN HTTPS):** `LFM3-Omni-2B-Uncensored` (FP16 PyTorch/CUDA on a dedicated 1-worke
> L8: - **Modular Reasoning Brain (`:8083`, `127.0.0.1` HTTP):** Isolated `llama-server.exe` running **Gemma 4 12B QAT + M

## 星数曲线

```mermaid
xychart-beta
    title "Recaperare/lfm3-cognitive-shunt 星数(近 3 点)"
    x-axis ["2026-12-16", "2026-12-31", "2027-01-02"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-16 3 → 2027-01-02 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `2c494e95fc2d` · [字段定义](../../DATASET.md)*
