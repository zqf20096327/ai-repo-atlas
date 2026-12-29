# OksanaSolutions35/xinference

⭐ 441 · Rust · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/OksanaSolutions35/xinference) · [官网](https://oksanasolutions35.github.io/xinference/) · 组织维护

**为工程师提供语言/图像/语音模型的统一推理服务平台**

Xinference 是一个模型推理平台，通过统一 API 提供开源的语言、图像与语音模型服务。README 以 Windows 10/11 工作站上一位机器学习工程师的视角描述日常使用：通过 xinference-local 在本地启动服务，用 Web UI 的 Launch Model 面板按模型家族选择并固定量化版本，监控 token 吞吐量并单独重启副本，内置聊天面板用于检查 prompt。交接通过 OpenAI 兼容端点完成，可导出模型配置与模型 UID。本页为独立撰写的参考页，非官方文档。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过统一 API 提供语言、图像、语音模型服务
- Web UI 支持按模型家族启动、固定量化版本与副本数
- 提供 OpenAI 兼容端点，客户端无需随模型更换而改动
- 支持单副本重启与内置聊天面板调试 prompt

## 适用场景

- 在工作站上常驻多个 LLM 并按需切换视觉模型供内部工具调用
- 向客户演示时通过统一端点服务多类模型
- 通过导出模型配置和 UID 向其他团队交接部署

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L1: Xinference - Unified Model Inference Server for Windows 10/11
> L20: A machine learning engineer at a small applied AI studio, running Xinference on a Windows 11 workstation for about 

## 星数曲线

```mermaid
xychart-beta
    title "OksanaSolutions35/xinference 星数(近 6 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 9 --> 480
    line [48, 184, 265, 374, 441, 441]
```

2026-12-24 48 → 2026-12-29 441（+393）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `6607b4092127` · [字段定义](../../DATASET.md)*
