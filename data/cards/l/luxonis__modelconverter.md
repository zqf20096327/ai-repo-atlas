# luxonis/modelconverter

⭐ 14 · Python · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/luxonis/modelconverter) · [官网](https://www.luxonis.com/) · 组织维护

**为 Luxonis 相机开发者转换 ONNX 等模型格式**

模型编译/转换工具库：将 ONNX、OpenVINO IR、TensorFlow Lite 模型转换为各代 Luxonis 相机兼容格式，提供 CLI 与 Python API。输入支持 NN Archive 或 YAML 配置，可控制颜色编码、mean/scale、布局等预处理参数；支持云端（HubAI SDK）或本地 Docker 运行转换，官方提供 RVC2/RVC3/RVC4 平台镜像，Hailo 平台镜像需手动构建。当前处于实验性公开 beta 阶段。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 支持 ONNX、OpenVINO IR、TensorFlow Lite 三种输入格式
- 提供 modelconverter CLI（PyPI 安装）与 Python API
- 官方 Docker 镜像覆盖 RVC2/RVC3/RVC4，支持 Hailo 手动构建
- 支持云端 HubAI 转换与本地转换两种方式

## 适用场景

- 为 Luxonis 相机部署前将训练好的模型转换为兼容格式
- 通过 NN Archive/YAML 配置管理输入编码与预处理参数
- 本地 Docker 环境下离线转换模型而不上传云端

## 场景标签

 · 领域:边缘 AI/模型部署工具链

## 证据(README 行号)

> L12: Convert your **ONNX**, **OpenVINO IR** and **TensorFlow Lite** models to a format compatible with any generation of
> L123: ## Online Usage

## 星数曲线

```mermaid
xychart-beta
    title "luxonis/modelconverter 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-02"]
    y-axis "stars" 13 --> 15
    line [14, 14]
```

2026-12-03 14 → 2027-01-02 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `9d030c5dfffa` · [字段定义](../../DATASET.md)*
