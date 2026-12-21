# DEEPX-AI/dx-runtime

⭐ 25 · Shell · NOASSERTION · 推送 2026-12-14 · [GitHub](https://github.com/DEEPX-AI/dx-runtime) · [官网](https://developer.deepx.ai/tech-docs/) · 组织维护

**为 DEEPX NPU 硬件提供模型推理运行时与驱动的目标端软件包**

DXNN SDK 的目标端组件捆绑包，通过 Git 子模块聚合五个组件：Linux 内核驱动、固件、DX-RT 运行时（C++/Python 运行 .dxnn 模型，含 dxrun 与 dxcli 工具）、DX-APP 示例应用、DX-STREAM GStreamer 流水线插件。提供统一安装脚本、一行式安装、APT 仓库与 Docker 镜像四种安装方式，需配合 DX-M1/DX-M1M/DX-H1 硬件，主机侧编译器在 DX-AllSuite 中另行提供。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 聚合驱动/固件/运行时/示例/流水线五组件，统一版本安装
- 支持 .sh 脚本、一行式、APT 仓库、Docker 四种安装方式
- dxcli 工具可检查 NPU 状态
- 提供 --runtime-only 等组件级安装选项

## 适用场景

- 在边缘设备上运行 .dxnn 模型做推理
- 用 GStreamer 搭建 Vision AI 流水线
- 给 DX-M1 M.2 加速卡部署驱动与固件

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L10: DX-Runtime is the target-side bundle of the DXNN® SDK. It brings the five components that run `.dxnn` models
> L18: |**DX-RT**|Runs `.dxnn` models from C++ or Python; `dxrun` and `dxcli` tools|`dx_rt`|
> L28: |**NPU**|DX-M1, DX-M1M or DX-H1 Quattro|

## 星数曲线

```mermaid
xychart-beta
    title "DEEPX-AI/dx-runtime 星数(近 2 点)"
    x-axis ["2026-11-22", "2026-12-21"]
    y-axis "stars" 24 --> 26
    line [25, 25]
```

2026-11-22 25 → 2026-12-21 25（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `016783b55f91` · [字段定义](../../DATASET.md)*
