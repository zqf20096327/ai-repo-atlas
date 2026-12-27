# Speech-Synthesis/AAA_Baselines

⭐ 18 · Python · MIT · 推送 2026-11-16 · [GitHub](https://github.com/Speech-Synthesis/AAA_Baselines) · 组织维护

**多层语音生物识别认证系统，含深度伪造检测与说话人验证**

基于 FastAPI + React + PostgreSQL 的语音认证研究项目：音频并行经过深度伪造检测（Wav2Vec2）、ASR 短语匹配（Whisper）与说话人验证（ECAPA-TDNN），再由 PolicyEngine 输出 APPROVE/DENY/STEP_UP/REVIEW/UNAVAILABLE 五种决策。声纹以 EMA 机制随注册更新，AES-256-GCM 加密存储，支持多租户 RLS 隔离与 GDPR 同意管理。附带银行与呼叫中心两个宿主演示应用，提供测试套件与多平台部署指南。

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

- 深度伪造检测、ASR 短语验证、说话人验证的多层并行管线
- 五结果 PolicyEngine 决策与 10 项 vishing 风险指标
- EMA 自适应声纹演进与 AES-256-GCM 静态加密
- 多租户 RLS 隔离与完整审计日志

## 适用场景

- 为高价值交易接入语音认证与伪造检测
- 呼叫中心实时分析通话转写的欺诈风险
- 研究多因素语音生物识别认证管线

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L12: A production-ready voice authentication system combining multiple security layers: deepfake detection (AD), phrase 
> L46: |L1 Model|ECAPA-TDNN (SpeechBrain)|192-dim speaker embeddings|
> L47: |L2 Model|Wav2Vec2 (HuggingFace)|Deepfake detection|

## 星数曲线

```mermaid
xychart-beta
    title "Speech-Synthesis/AAA_Baselines 星数(近 3 点)"
    x-axis ["2026-11-28", "2026-12-17", "2026-12-27"]
    y-axis "stars" 17 --> 20
    line [19, 18, 18]
```

2026-11-28 19 → 2026-12-27 18（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `8fe17aa78e6d` · [字段定义](../../DATASET.md)*
