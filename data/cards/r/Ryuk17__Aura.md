# Ryuk17/Aura

⭐ 14 · C · Apache-2.0 · 推送 2026-11-16 · [GitHub](https://github.com/Ryuk17/Aura) · 个人维护 · 中文 README

**面向 Linux SBC 的端侧全离线语音 Agent 运行时**

以 C11 编写的语音 Agent 运行时库，把麦克风采集、语音算法链（VAD/KWS/声纹/ASR）、对话生成、TTS 与播放串成低延迟流式管线，提供状态机、事件总线、有界队列、背压、打断（barge-in）等运行时能力。本体只做运行时，算法与模型权重在 soundproof 仓库，经纯 C ABI 接入。目标平台为树莓派等 Linux SBC，端侧离线为主，云端仅作增强。通过 CMake 构建，支持交叉编译，LLM 后端仍为 mock（Phase C2）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 纯 C 对外 API，C/C++/Rust/Android JNI 可直接调用
- 可配置算法链语法，装配期校验算法名与参数
- 对话状态机支持 barge-in 打断（停播+中止推理+取消当前 turn）
- host_sim 在无硬件、无模型条件下跑通全链路仿真

## 适用场景

- 在树莓派等 SBC 上搭建全离线语音助手
- 为嵌入式设备集成低延迟语音对话管线
- 以 C API 在自有应用中嵌入语音 Agent 能力

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L17: **Aura 只做运行时**：音频 I/O、pipeline、事件总线、状态机、Agent 数据流中间件、
> L3: > 面向 Linux SBC 的端侧 Voice Agent 运行时。

## 星数曲线

```mermaid
xychart-beta
    title "Ryuk17/Aura 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-04", "2027-01-01"]
    y-axis "stars" 13 --> 16
    line [15, 14, 14]
```

2026-12-03 15 → 2027-01-01 14（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `261cc4cde75b` · [字段定义](../../DATASET.md)*
