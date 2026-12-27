# onnx/turnkeyml

⭐ 247 · Python · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/onnx/turnkeyml) · 组织维护

**面向 ONNX 工作流的 no-code CLI 工具链**

TurnkeyML 提供 no-code 命令行界面，用于执行 ONNX 工作流：用户可用 `turnkey` 发现 PyTorch 模型、将其导出为 ONNX，并按可配置序列运行工具。支持 Python 3.11–3.12，在 Windows 和 Linux 上测试；通过 PyPI 安装，也支持源码检出方式用于开发本体。提供 discover/export-pytorch 等工具命令、插件机制（自定义工具与设备）以及 Slurm 可选依赖。由 ONNX Model Zoo 特别兴趣组（SIG）赞助维护，采用 Apache 2.0 许可。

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

- no-code CLI 发现 PyTorch 模型并导出为 ONNX
- 以可配置序列运行工具链
- 插件机制支持扩展自定义工具与设备
- 内置 selftest 示例模型便于上手

## 适用场景

- 将 PyTorch 模型批量导出为 ONNX 格式
- 以命令行序列化方式执行 ONNX 模型处理流程
- 通过插件机制扩展自定义工具与设备支持

## 场景标签

 · 领域:AI 模型工具链

## 证据(README 行号)

> L7: TurnkeyML provides a no-code CLI for ONNX workflows. Use `turnkey` to discover
> L8: PyTorch models, export them to ONNX, and run tools in configurable sequences.
> L73: This project is sponsored by the ONNX Model Zoo special interest group (SIG). It is maintained by @danielholanda @j

## 星数曲线

```mermaid
xychart-beta
    title "onnx/turnkeyml 星数(近 3 点)"
    x-axis ["2026-11-28", "2026-12-06", "2026-12-27"]
    y-axis "stars" 246 --> 249
    line [248, 247, 247]
```

2026-11-28 248 → 2026-12-27 247（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `65f545c3042b` · [字段定义](../../DATASET.md)*
