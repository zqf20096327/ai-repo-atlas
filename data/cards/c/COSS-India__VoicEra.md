# COSS-India/VoicEra

⭐ 330 · Python · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/COSS-India/VoicEra) · [官网](https://voicera.mintlify.app/docs/guides) · 组织维护

**自托管实时语音 AI 平台：搭建电话语音对话代理**

开源的自托管语音 AI 基础设施层，将实时 STT、TTS、LLM 对话代理与电话（Vobiz/Plivo）集成组合为可部署系统。控制面与实时执行分离：API 负责代理、活动与编排，Runtime 处理通话音频与模型交互，Dashboard 为操作界面，Workers 执行异步任务。STT/TTS/LLM 与电话服务通过 provider registry 可替换，支持云端 API 或本地模型网关；面向印度语言与低资源语言做了集成设计。Apache 2.0 许可。本产品不提供电话账户或 AI 推理，需自备模型与电话服务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 控制面/实时执行分离的架构（API、Runtime、Dashboard、Workers、Storage）
- STT、TTS、LLM 与电话服务均可通过 provider registry 替换
- 可选模型服务器以统一网关暴露自托管 STT/TTS/LLM
- 集成 Bhashini、AI4Bharat、MahaVISTAAR 等印度语言语音与语言技术

## 适用场景

- 搭建呼入/呼出的电话语音 AI 代理
- 在自有基础设施上部署语音 AI 并保留通话数据主权
- 为政府/NGO 等场景构建印度语或低资源语言的语音服务
- 浏览器测试场景下无需电话线路即可调试代理

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L22: VoicEra is an open infrastructure layer that puts those choices back with the operator.
> L79: - **Runtime** — live call audio and model interaction.
> L83: - **Providers** — interchangeable AI and telephony integrations.

## 星数曲线

```mermaid
xychart-beta
    title "COSS-India/VoicEra 星数(近 13 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-22", "2026-12-24", "2026-12-28", "2026-12-31", "2027-01-02"]
    y-axis "stars" 317 --> 331
    line [318, 319, 322, 323, 324, 325, 326, 327, 329, 330, 329, 330, 330]
```

2026-12-03 318 → 2027-01-02 330（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `94870ddfed88` · [字段定义](../../DATASET.md)*
