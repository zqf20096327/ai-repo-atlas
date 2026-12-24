# COSS-India/VoicEra

⭐ 330 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/COSS-India/VoicEra) · [官网](https://voicera.mintlify.app/docs/guides) · 组织维护

**自托管语音 AI 平台：电话语音代理的构建基础设施**

Apache 2.0 许可的自托管实时语音 AI 基础设施层，用于构建支持电话呼入/呼出的对话代理。平台分离控制面（FastAPI、Dashboard、Workers）与实时执行面（Runtime），STT、TTS、LLM 与电话供应商通过注册表与稳定接口接入，可在云 API 与本地模型间组合替换。默认 Docker Compose 启动，含 MinIO 等自托管存储；本体不提供电话账户与模型推理，需用户自备。面向政府、NGO、公益组织及需要数据主权的运营方，重点支持印度语言与低资源语言。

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

- STT/TTS/LLM/电话供应商可插拔，通过 provider registry 注册
- 自托管设计：通话媒体、转录、录音保留在用户基础设施内
- 可选 model server 以统一网关暴露自托管 STT/TTS/LLM
- 集成 Bhashini、AI4Bharat 等印度语言语音与语言技术

## 适用场景

- 搭建印度语言的呼入/呼出电话语音代理
- 在自有服务器上部署语音 AI 并保留通话数据
- 以本地模型与云 API 混合方式运行对话代理
- 为低资源语言构建语音交互应用

## 场景标签

`语音 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L22: VoicEra is an open infrastructure layer that puts those choices back with the operator.
> L25: - **Provider neutral** — swap STT, TTS, LLM, and telephony providers without rewriting the platform.
> L83: - **Providers** — interchangeable AI and telephony integrations.

## 星数曲线

```mermaid
xychart-beta
    title "COSS-India/VoicEra 星数(近 10 点)"
    x-axis ["2026-11-25", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-22", "2026-12-24"]
    y-axis "stars" 317 --> 331
    line [318, 319, 322, 323, 324, 325, 326, 327, 329, 330]
```

2026-11-25 318 → 2026-12-24 330（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `aab915fadcc2` · [字段定义](../../DATASET.md)*
