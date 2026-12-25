# MohammadFayasKhan/AIPoweredHealthIntelligenceSystem

⭐ 3 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/MohammadFayasKhan/AIPoweredHealthIntelligenceSystem) · [官网](aipoweredhealthintelligencesystem-fmedfcdwajdnfmac.centralindia-01.azurewebsites.net) · 个人维护

**面向健康监测的多模态物联网遥测+临床 RAG+语音平台**

以 FastAPI 全栈应用形式整合四类数据流：NodeMCU ESP8266 传感器（HW-227 心率、GY-906 红外体温、DHT11）经 HTTPS 上传遥测；摄像头/ESP32-CAM 输入经 MediaPipe 人脸定位、YOLOv8n-cls/YOLO11n-cls 表情分类、EAR 瞌睡检测与 Grad-CAM 可解释性分析；BM25+FAISS 混合检索的临床文档问答并输出 [C1] 类引用；由 6-Agent LangGraph 工作流编排建议生成，ONEE 语音伴侣经 Fish Audio TTS 与 Groq Whisper VAD 实现流式语音交互。数据存于 SQLite，视觉帧驻留内存并支持 24 小时清除。README 未给出安装章节的可见部分（候选标注窗外行含 Docker 与源码方式），硬件传感器部分为配套节点。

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

- ESP8266 生理遥测与摄像头视觉分析在统一 4-Tab 工作台呈现
- 混合 BM25+FAISS RRF 检索并附 [C1]/[C2] 内联临床引用
- Grad-CAM 动态归因与 EAR 数学阈值瞌睡估计
- 6-Agent LangGraph 工作流与流式 TTS 语音伴侣 ONEE

## 适用场景

- 用自建传感器节点实时查看心率与体温遥测
- 通过摄像头获得表情与瞌睡状态分析及可解释热力图
- 就健康问题获得带临床文档引用的 RAG 问答
- 用语音与 ONEE 伴侣对话并打断播报

## 场景标签

`RAG` `文档问答` `多模态` `语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L3: **An end-to-end, multimodal Health Intelligence, Computer Vision Wellness & Clinical Hybrid RAG platform unifying li
> L115: The **AI Powered Health Intelligence System** unifies **real embedded physiological telemetry**, **computer vision
> L123: 5. **Hybrid Medical RAG & Clinical NLP Lab:** Fuses dense `all-MiniLM-L6-v2` FAISS retrieval with BM25 via Recipro

## 星数曲线

```mermaid
xychart-beta
    title "MohammadFayasKhan/AIPoweredHealthIntelligenceSystem 星数(近 2 点)"
    x-axis ["2026-12-16", "2026-12-25"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-16 3 → 2026-12-25 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `26d6af1b86aa` · [字段定义](../../DATASET.md)*
