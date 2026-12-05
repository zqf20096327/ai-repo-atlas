# sgl-project/sglang-omni

⭐ 2,009 · Python · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/sgl-project/sglang-omni) · [官网](https://sgl-project.github.io/sglang-omni/) · 组织维护

**面向全双工/语音/多模态模型的多阶段推理服务运行时**

SGLang-Omni 是一个面向 omni、语音与 TTS 模型的多阶段服务运行时：将生成过程拆分为预处理、编码器、自回归引擎、talker、解码器、vocoder 等阶段，由各阶段专属调度器协调，控制面与中继数据面通过共享内存、NCCL、NIXL、Mooncake 后端搬运张量。对外暴露 OpenAI 兼容端点（对话、语音生成、转写、实时全双工），并与 SGLang 组合完成自回归调度与模型执行。硬件上默认支持 NVIDIA CUDA，另支持 Intel XPU 与实验性 Apple Silicon。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多阶段建模：预处理→编码→自回归→vocoder 的管线拓扑与阶段生命周期管理
- OpenAI 兼容 API 覆盖多模态对话、语音生成、流式语音与转写
- 传输感知执行：共享内存、NCCL、NIXL、Mooncake 数据面后端
- 支持全双工实时对话、级联语音助手、音乐生成与说话人分离

## 适用场景

- 部署 TTS/ASR/全双工语音模型的流式推理服务
- 用 OpenAI 兼容端点搭建语音助手（ASR→LLM→TTS 级联）
- 在 Intel Arc GPU 上跑多模态与语音模型推理

## 场景标签

`推理引擎` `多模态` · 领域:感知与多模态

## 证据(README 行号)

> L38: SGLang-Omni is a multi-stage serving runtime for omni, speech, and TTS models. Its design target is multi-stage dec
> L43: - **API surface**: OpenAI-compatible endpoints expose multimodal chat, speech generation, batch speech, streaming s

## 星数曲线

```mermaid
xychart-beta
    title "sgl-project/sglang-omni 星数(近 26 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 1572 --> 2048
    line [1665, 1611, 1716, 1746, 1758, 1771, 1778, 1785, 1794, 1803, 1816, 1826, 1838, 1869, 1885, 1907, 1922, 1935, 1942, 1954, 1961, 1966, 1982, 1996, 2003, 2009]
```

2026-11-02 1,665 → 2026-12-05 2,009（+344）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `3de959e16e48` · [字段定义](../../DATASET.md)*
