# alheekmahlib/alquranalkareem

⭐ 160 · Dart · 推送 2026-12-10 · [GitHub](https://github.com/alheekmahlib/alquranalkareem) · [官网](https://alhikmah.vexaltech.dev/download/quran) · 组织维护

**开源多平台《古兰经》应用：诵读校验、AI 助手与伊斯兰知识库**

基于 Flutter 的免费开源《古兰经》应用，覆盖 Android、iOS、macOS、Windows、Linux 与 web，采用法赫德国王复杂版《古兰经》。功能包括逐页/逐节阅读、词级点读、诵读背诵测试（Tasmee）、数十位诵经师音频、多部经注与译本、赞词集、希吉来历与跨设备 QR 同步。AI 部分：使用 ONNX 语音模型在设备本地逐词校验诵读；自然语言经文搜索由统一 LLM 层驱动（OpenRouter/Zai/Mistral 可配置），密钥经 Midad 网关保存在服务端，应用内不含 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 设备端 ONNX 语音模型逐词校验诵读（Tasmee/纠错/跟读三模式）
- 自然语言经文问答，BM25+向量嵌入混合检索与 MCP 知识服务
- Midad 网关（Cloudflare Worker）持有模型密钥，应用内不含 API key
- 支持 10 种语言，六套独立发布工作流产出各商店安装包

## 适用场景

- 背诵《古兰经》时逐词检测并纠正发音错误
- 离线阅读经文、查阅多部经注与译本
- 用自然语言提问并获得有出处的经文答案
- 多设备间免账号同步书签与诵读进度

## 场景标签

`语音识别` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L57: **Al-Quran Al-Kareem (القرآن الكريم — مكتبة الحكمة)** is a free, open-source Quran application built with Flutter f
> L73: The flagship section. Open the Quran page, tap the mic, and recite — the app verifies your recitation word by word,
> L95: - **Natural-language Quran search** — ask questions and get answers grounded in the Quran, powered by a unified LLM

## 星数曲线

```mermaid
xychart-beta
    title "alheekmahlib/alquranalkareem 星数(近 7 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-28", "2026-12-17"]
    y-axis "stars" 155 --> 161
    line [156, 157, 158, 159, 160, 159, 159]
```

2026-11-18 156 → 2026-12-17 159（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `42a0d871f4ac` · [字段定义](../../DATASET.md)*
