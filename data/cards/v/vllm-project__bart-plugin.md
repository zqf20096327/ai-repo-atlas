# vllm-project/bart-plugin

⭐ 14 · Python · Apache-2.0 · 推送 2026-11-09 · [GitHub](https://github.com/vllm-project/bart-plugin) · 组织维护

**为 vLLM 推理引擎添加 BART/Florence-2 模型支持的插件**

vLLM 官方插件仓库，通过 vllm.general_plugins 入口点将 BART 编码器-解码器模型与微软 Florence-2 视觉语言模型注册到 vLLM 模型注册表。支持交叉注意力、多模态流水线、量化与张量并行，encoder 批处理采用无 padding 的变长注意力并合并相同输入。依赖 vLLM 0.24.0+ 与 uv 包管理，安装后由 vLLM 自动发现加载。仅限 MRV2 架构，MBart 支持尚在 TODO。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 entry point 机制注册 BART/Florence-2 到 vLLM ModelRegistry
- 支持量化、张量并行与 vLLM 多模态流水线
- encoder 批处理无 padding、相同输入只编码一次
- 提供 CNN/DailyMail 摘要评测脚本与插件加载验证脚本

## 适用场景

- 在 vLLM 中运行 facebook/bart-large-cnn 做摘要推理
- 用 vLLM 服务 Florence-2 视觉语言模型
- 对 BART 类模型启用量化与分布式推理

## 场景标签

`推理引擎` `多模态` · 领域:感知与多模态

## 证据(README 行号)

> L3: This plugin adds support for BART (Bidirectional and Auto-Regressive Transformers) and Florence-2 models to vLLM's i
> L70: 1. **Entry Point**: Registered via the `vllm.general_plugins` entry point in the package metadata
> L76: vLLM automatically discovers plugins using Python's entry point mechanism. The plugin is registered under the `vllm

## 星数曲线

```mermaid
xychart-beta
    title "vllm-project/bart-plugin 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-29"]
    y-axis "stars" 13 --> 15
    line [14, 14]
```

2026-11-30 14 → 2026-12-29 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `19511dfc47fc` · [字段定义](../../DATASET.md)*
