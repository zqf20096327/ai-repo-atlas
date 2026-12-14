# COSS-India/VoicEra

⭐ 325 · Python · Apache-2.0 · 推送 2026-12-14 · [GitHub](https://github.com/COSS-India/VoicEra) · [官网](https://voicera.mintlify.app/docs/guides) · 组织维护

**自托管语音 AI 基础设施：为运营者搭建电话语音代理**

以 Apache 2.0 许可发布的自托管语音 AI 平台，将 STT、TTS、LLM 与电话服务整合为可部署系统，支持呼入/呼出电话代理与印度语言及低资源语言。平台分离控制面（API/Dashboard/Workers）与实时执行（Runtime），AI 与电话集成通过 provider registry 以稳定接口注册，可替换而不改核心运行时；不提供电话账号或 AI 推理，用户自备模型、电话账户与基础设施。安装需 Docker，脚本一键启动服务栈。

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

- STT/TTS/LLM/电话 provider 均可替换，经 provider registry 注册
- 自托管设计，通话媒体、转录与录音保留在用户基础设施
- 可选 model server 将自托管模型经统一网关暴露
- 集成 Bhashini、AI4Bharat 等印度语言与低资源语言能力

## 适用场景

- 搭建支持印度语言的呼入/呼出电话语音代理
- 政府或 NGO 自托管部署数据不出基础设施的语音 AI
- 结合云端 API 与本地模型构建混合语音代理

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L3: **Open-source infrastructure for self-hosted, real-time voice AI.**
> L22: VoicEra is an open infrastructure layer that puts those choices back with the operator.
> L65: You bring the models and telephony account. VoicEra connects them into a deployable system.

## 星数曲线

```mermaid
xychart-beta
    title "COSS-India/VoicEra 星数(近 8 点)"
    x-axis ["2026-11-15", "2026-11-19", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14"]
    y-axis "stars" 317 --> 326
    line [319, 318, 319, 322, 323, 324, 325, 325]
```

2026-11-15 319 → 2026-12-14 325（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `083267ce3c24` · [字段定义](../../DATASET.md)*
