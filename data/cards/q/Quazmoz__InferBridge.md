# Quazmoz/InferBridge

⭐ 61 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/Quazmoz/InferBridge) · 个人维护

**为 Intel CPU/GPU/NPU 用户提供基于 OpenVINO 的本地 LLM 推理服务器**

基于 OpenVINO GenAI 的本地推理服务器与工作台，支持在 Intel CPU/GPU/NPU 上运行语言与视觉模型，提供聊天 UI、嵌入与重排序槽位、模型发现/下载/转换/校验/加载全流程管理，并通过 OpenAI 兼容 API 供外部客户端接入。分发形态包括 Windows 安装包/便携 ZIP、Linux deb/rpm/tar 包与源码运行；README 明确不需要 Docker，NVIDIA CUDA 与 AMD GPU 后端不在支持范围，上下文编辑上限 262,144 tokens。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 兼容 API 供脚本、编程助手与家庭实验室工作流接入
- Intel CPU/GPU/NPU 设备发现、基准对比与执行设备核验
- 模型查找、导入、下载、转换、校验、加载、卸载与恢复的完整工作流
- 聊天、视觉、嵌入与重排序角色可分别常驻加载

## 适用场景

- 在没有云推理账号的场景下本地运行语言与视觉模型
- 把本地模型通过 OpenAI 兼容 API 接入 n8n 等外部客户端
- 在 Intel NPU/GPU 上对比不同设备与量化配置的推理表现

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L5: InferBridge is an open-source local AI workstation and inference server powered by **OpenVINO GenAI**. Chat with loc
> L24: - **One engine, multiple clients:** a native WinUI 3 Windows application, a local browser UI and a shared FastAPI s
> L157: |Windows 11 x64 / Intel CPU|Primary platform; useful baseline for isolating model and driver issues.|

## 星数曲线

```mermaid
xychart-beta
    title "Quazmoz/InferBridge 星数(近 7 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-24"]
    y-axis "stars" 55 --> 62
    line [56, 57, 58, 59, 60, 61, 61]
```

2026-11-25 56 → 2026-12-24 61（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `381c0ea2c433` · [字段定义](../../DATASET.md)*
