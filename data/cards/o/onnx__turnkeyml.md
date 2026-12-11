# onnx/turnkeyml

⭐ 247 · Python · Apache-2.0 · 推送 2026-12-08 · [GitHub](https://github.com/onnx/turnkeyml) · 组织维护

**面向 ONNX 工作流的无代码 CLI 工具链**

TurnkeyML 提供 `turnkey` 命令行工具，用于发现 PyTorch 模型、将其导出为 ONNX 格式，并按可配置序列运行工具链。要求 Python 3.11，支持 Windows 与 Linux，可从 PyPI 安装或源码检出开发；提供插件机制扩展自定义工具与设备，另附演示、工作流指南与 CLI/API 参考文档。原仓库中的 Lemonade SDK 已迁移至独立仓库，需单独安装。项目由 ONNX Model Zoo SIG 赞助维护，采用 Apache 2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 无代码 CLI 发现 PyTorch 模型并导出为 ONNX
- 可配置序列运行工具链
- 插件机制扩展自定义工具与设备
- 内置自测模型，支持 Bash 与 PowerShell

## 适用场景

- 将 PyTorch 模型批量导出为 ONNX 格式
- 以命令行方式串联 ONNX 模型处理流程
- 通过插件为自有设备/工具接入 Turnkey 工作流

## 场景标签

 · 领域:AI 工具链/模型工作流

## 证据(README 行号)

> L7: TurnkeyML provides a no-code CLI for ONNX workflows. Use `turnkey` to discover
> L8: PyTorch models, export them to ONNX, and run tools in configurable sequences.

## 星数曲线

```mermaid
xychart-beta
    title "onnx/turnkeyml 星数(近 4 点)"
    x-axis ["2026-11-12", "2026-11-18", "2026-12-06", "2026-12-11"]
    y-axis "stars" 246 --> 249
    line [247, 248, 247, 247]
```

2026-11-12 247 → 2026-12-11 247（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `f5a12a74b40b` · [字段定义](../../DATASET.md)*
