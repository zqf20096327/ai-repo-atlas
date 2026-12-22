# Zakarialabib/smeMaster

⭐ 10 · TypeScript · Apache-2.0 · 推送 2026-10-26 · [GitHub](https://github.com/Zakarialabib/smeMaster) · [官网](https://github.com/Zakarialabib/smeMaster/tree/dev/docs) · 个人维护

**面向中小企业的本地优先桌面商务工作台（邮件/CRM/营销/自动化）**

基于 Tauri v2 + React 19 + Rust 构建的桌面端（Windows/Linux/macOS）与 Android 应用，将多账户邮件、联系人 CRM、营销活动、日历、任务、自动化规则、PGP 加密与送达性工具整合在本地运行，数据存于 SQLite。AI 为其中功能模块：基于 provider 的分类/写作/摘要助手、本地语义搜索与 RAG UI，以及经 sherpa-onnx 的离线 STT/TTS（无需 API key）。当前处于 v1.0.0-rc，需从源码构建，签名安装包尚在路线图。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 邮件（Gmail API + IMAP/SMTP）、CRM、活动、日历、任务、自动化一体集成
- 离线语音 STT/TTS 经 sherpa-onnx 在设备端运行，无需 API key
- 本地语义搜索与 RAG 功能（AI RAG UI）
- Sequoia OpenPGP 集成加密邮件，5 种语言含阿拉伯语 RTL

## 适用场景

- 中小企业在本地统一管理客户邮件、联系人分组与营销活动
- 无网络环境下使用离线语音输入与朗读
- 对业务邮件做本地语义搜索与摘要

## 场景标签

`语音合成` `RAG` `语义搜索` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L13: > **One-liner:** A desktop-first, local-first workspace for small and medium businesses — email, contacts, campaign
> L31: |🤖|**AI**|Provider-based assistants for categorization, writing, summaries, inbox queries|
> L32: |🎙️|**Offline speech**|On-device STT + TTS via sherpa-onnx — no API key, no network, audio never leaves the machine

## 星数曲线

```mermaid
xychart-beta
    title "Zakarialabib/smeMaster 星数(近 2 点)"
    x-axis ["2026-12-16", "2026-12-22"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-16 10 → 2026-12-22 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `d845bd2b3dfb` · [字段定义](../../DATASET.md)*
