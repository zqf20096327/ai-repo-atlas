# alheekmahlib/alquranalkareem

⭐ 163 · Dart · 推送 2026-12-30 · [GitHub](https://github.com/alheekmahlib/alquranalkareem) · [官网](https://alhikmah.vexaltech.dev/download/quran) · 组织维护

**开源多平台古兰经应用：背诵检测与 AI 检索**

基于 Flutter 的开源古兰经应用，覆盖 Android/iOS/macOS/Windows/Linux/Web，文本采用法赫德国王版。功能包括逐页/逐节阅读、数十位诵读者音频、经注与圣训书库、赞词、希吉来历、QR 码免账号设备同步。AI 部分有两块：基于 ONNX 语音模型在设备端逐词校验背诵（Tasmee 三种模式）；自然语言搜索经文/经注，模型仅选择检索式，检索用 BM25+向量混合，模型调用经 Midad 网关（Cloudflare Worker）保存密钥。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- ONNX 语音模型在设备端逐词校验背诵，含背诵测试/纠错/跟读三种模式
- 自然语言搜索：模型只挑检索式，BM25+向量嵌入+MCP 知识服务混合检索并给出处
- QR 码配对的多设备免账号同步（自托管 Cloudflare Worker + D1）
- 应用内不含 API key，密钥保存在服务端网关

## 适用场景

- 逐词检测并纠正古兰经背诵发音
- 用自然语言查找经文及其经注出处
- 离线阅读、听诵经音频并管理诵读进度

## 场景标签

`语音识别` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L57: **Al-Quran Al-Kareem (القرآن الكريم — مكتبة الحكمة)** is a free, open-source Quran application built with Flutter f
> L73: The flagship section. Open the Quran page, tap the mic, and recite — the app verifies your recitation word by word,
> L95: - **Natural-language Quran search** — ask a question and get the matching texts quoted from the Quran, tafsir and l

## 星数曲线

```mermaid
xychart-beta
    title "alheekmahlib/alquranalkareem 星数(近 6 点)"
    x-axis ["2026-12-04", "2026-12-18", "2026-12-24", "2026-12-25", "2026-12-30", "2027-01-02"]
    y-axis "stars" 158 --> 164
    line [159, 160, 161, 162, 163, 163]
```

2026-12-04 159 → 2027-01-02 163（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `225e9a434b29` · [字段定义](../../DATASET.md)*
