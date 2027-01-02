# deshmukhsheng74/koboldcpp

⭐ 575 · Rust · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/deshmukhsheng74/koboldcpp) · [官网](https://deshmukhsheng74.github.io/koboldcpp/) · 个人维护

**面向 Windows/Linux 本地用户与开发者的单文件 GGUF LLM 推理引擎**

Koboldcpp 是一个单文件形式的 GGUF 本地推理引擎，支持量化模型加载、CPU 与 GPU 层卸载，并内置 OpenAI 兼容的 API 服务器与 Kobold Lite 网页界面。README 以 Windows 10/11 用户参考页形式呈现：通过安装器启动、指向 GGUF 模型文件、设置 GPU 层数与上下文大小并保存预设，服务器可在后台持续运行；用户可经网页 UI 对话，或通过兼容端点被自定义脚本调用。许可证为 MIT。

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

- 单文件运行，支持 GGUF 量化模型加载
- CPU 与 GPU 层卸载，可调节 GPU 层数滑块
- 内置 OpenAI 兼容 API 服务器
- 自带 Kobold Lite 网页界面，支持预设与采样参数调整

## 适用场景

- 在 Windows 桌面后台运行本地 GGUF 模型辅助写作
- 为自定义脚本提供本地 OpenAI 兼容 API 端点
- 通过预设管理不同项目的模型与上下文配置

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L5:  Koboldcpp, GGUF inference, local LLM, OpenAI-compatible API, Windows CPU GPU offload
> L59: Koboldcpp is developed as an open-source project; Kobold Lite is its bundled web interface. GGUF is a model file fo

## 星数曲线

```mermaid
xychart-beta
    title "deshmukhsheng74/koboldcpp 星数(近 9 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 0 --> 627
    line [49, 183, 263, 370, 438, 493, 559, 575, 575]
```

2026-12-24 49 → 2027-01-02 575（+526）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `5fd2c9e96d4d` · [字段定义](../../DATASET.md)*
