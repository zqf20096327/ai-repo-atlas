# habedi/omni-lpr

⭐ 28 · Python · MIT · 推送 2026-11-02 · [GitHub](https://github.com/habedi/omni-lpr) · 个人维护

**自托管车牌识别服务器，经 REST 与 MCP 提供识别能力**

可自托管的车牌识别（ALPR）服务器，通过 REST API 与 MCP 双接口暴露识别工具，既可作独立 ALPR 微服务，也可作为 AI agent 与 LLM 的 ALPR 工具箱。提供从完整图片检测识别车牌、从已裁剪图片识别文本、列出可用模型等工具；基于 Starlette 实现异步 I/O。安装后单命令启动，默认监听 127.0.0.1:8000，带 Swagger 文档与健康检查端点。README 注明项目处于早期开发阶段，可能出现 bug 与破坏性 API 变更。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- REST API 与 MCP 双接口暴露 ALPR 工具
- 支持 CPU（ONNX）、Intel CPU（OpenVINO）、NVIDIA GPU（CUDA）加速
- 预构建 Docker 镜像（CPU/OpenVINO/CUDA 三种）
- pip 安装后单命令启动，含 Swagger 交互文档

## 适用场景

- 把车牌识别部署为独立微服务供任意语言的应用调用
- 给支持 MCP 的 AI agent / LLM 客户端（如 LM Studio）接入车牌识别工具
- 独立于主应用单独扩展 ALPR 服务

## 场景标签

`OCR` · 领域:感知与多模态

## 证据(README 行号)

> L17: A multi-interface (REST and MCP) server for automatic license plate recognition
> L20: and the Model Context Protocol (MCP). It can be used both as a standalone ALPR microservice and as an ALPR toolbox 
> L122: The server also exposes its tools over the MCP for integration with AI agents and LLMs. The MCP endpoint is availa

## 星数曲线

```mermaid
xychart-beta
    title "habedi/omni-lpr 星数(近 3 点)"
    x-axis ["2026-11-22", "2026-12-02", "2026-12-21"]
    y-axis "stars" 26 --> 29
    line [27, 28, 28]
```

2026-11-22 27 → 2026-12-21 28（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `4e2bf8d38ca8` · [字段定义](../../DATASET.md)*
