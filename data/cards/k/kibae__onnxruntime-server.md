# kibae/onnxruntime-server

⭐ 201 · C++ · MIT · 推送 2026-12-24 · [GitHub](https://github.com/kibae/onnxruntime-server) · 个人维护

**为 ONNX 模型提供 TCP/HTTP REST 推理 API 的服务器**

将导出为 ONNX 格式的模型以目录结构方式放置后即可通过 TCP 与 HTTP/HTTPS REST API 提供推理服务，无需额外编写代码；自动解析模型输入/输出生成类型与形状信息，内置 Swagger API 文档，每个会话可选择 CPU 或 CUDA 执行。支持通过 Docker 镜像运行，提供 Arch Linux AUR 包与源码编译安装；依赖 ONNX Runtime、Boost、CMake 等系统组件，HTTPS 与 GPU 支持为可选配置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 放置 ONNX 文件到目录结构即自动提供推理 API，无需额外代码
- 支持 TCP、HTTP/HTTPS 多种后端，内置 Swagger 文档
- 每个会话可选 CPU 或 CUDA 执行
- 所有命令行选项可用环境变量设置，适配容器运行

## 适用场景

- 把多环境训练导出的 ONNX 模型快速暴露为 REST 推理接口
- 团队协作时通过 Swagger 文档测试模型输入输出
- 在 Docker 容器中以环境变量配置运行推理服务

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L11: - **The ONNX Runtime Server is a server that provides TCP and HTTP/HTTPS REST APIs for ONNX inference.**
> L12: - ONNX Runtime Server aims to provide simple, high-performance ML inference and a good developer experience.
> L13:  - If you have exported ML models trained in various environments as ONNX files, you can provide inference APIs

## 星数曲线

```mermaid
xychart-beta
    title "kibae/onnxruntime-server 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-27", "2027-01-02"]
    y-axis "stars" 199 --> 202
    line [200, 201, 201]
```

2026-12-04 200 → 2027-01-02 201（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `5ea6db46551b` · [字段定义](../../DATASET.md)*
