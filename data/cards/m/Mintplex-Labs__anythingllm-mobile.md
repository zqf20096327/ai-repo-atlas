# Mintplex-Labs/anythingllm-mobile

⭐ 255 · TypeScript · GPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/Mintplex-Labs/anythingllm-mobile) · [官网](https://anythingllm.com/mobile) · 组织维护

**本地优先的移动端 AI 助手，数据留在手机上**

Mintplex Labs 出品的 Android AI 助手应用，采用混合架构：手机作为 agent harness，模型可来自端侧 GGUF 推理、局域网内 LM Studio/AnythingLLM Desktop/llama.cpp 或云服务商。功能包括系统级默认助手、任意应用内划词处理、定时后台任务、端侧 RAG（PDF/Word/Excel，嵌入与重排序均在设备上）、带引用的网页搜索、文档生成、记忆系统与聊天导出。需 Google Play 下载；iOS 未支持。贡献需签署 CLA。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 端侧 GGUF 推理（llama.rn），离线可用，含多模态图像对话
- 端侧 RAG：嵌入、向量库与重排序全部在设备上运行
- 可设为手机默认助手并读取屏幕内容，划词润色/总结/解释
- 支持数十个本地与云端 provider，自动发现模型

## 适用场景

- 离线环境下在手机上私有使用 LLM 助手
- 对手机里的 PDF/Word/Excel 做本地文档问答
- 设置定时任务如每日新闻摘要并在锁屏收到通知

## 场景标签

`AI 助手` `文档问答` `RAG` · 领域:对话与助手

## 证据(README 行号)

> L28: Mobile devices, even the most cutting edge, are quite limited in models they can run before they overheat or run ou
> L76: - **On-device LLM inference** - Run GGUF models locally with llama.rn (llama.cpp for React Native). Works with no s
> L106: |On-device (GGUF via llama.rn)|Local inference, works offline|

## 星数曲线

```mermaid
xychart-beta
    title "Mintplex-Labs/anythingllm-mobile 星数(近 20 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-13", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 213 --> 258
    line [216, 218, 219, 222, 225, 226, 227, 230, 233, 235, 238, 242, 243, 245, 248, 249, 251, 254, 255, 255]
```

2026-12-04 216 → 2027-01-02 255（+39）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `7ef945f9cb79` · [字段定义](../../DATASET.md)*
