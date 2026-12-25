# deepinfra/deepinfra-node

⭐ 21 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/deepinfra/deepinfra-node) · [官网](https://deepinfra.com/) · 组织维护

**给开发者提供 DeepInfra 推理 API 的 TypeScript 封装库**

DeepInfra 官方 TypeScript/JavaScript 客户端库，通过 npm 安装后可调用其推理 API：文本生成、文本嵌入、文生图（SDXL 等）、自动语音识别、目标检测、token 分类、fill mask、图像分类、零样本图像分类、文本分类等模型接口，示例以 Mixtral、GTE Base、SDXL 为例，调用需 DeepInfra API key。另提供 Sandbox 功能：创建隔离 Linux microVM，在其内运行 bash/python，支持自定义容器镜像、Docker 命令、网络规则（public/allowlist/blocked）、流式输出与类型化错误。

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

- 封装 DeepInfra 推理 API 的多类模型接口（文本生成/嵌入/图像/语音/分类）
- Sandbox：隔离 Linux microVM，可在内运行 bash/python 并出入文件
- 支持自定义容器镜像与沙箱内 Docker/compose
- 网络规则（public/allowlist/blocked）与类型化错误（401/404/409/429/503）

## 适用场景

- 从 Node.js/TypeScript 应用调用 DeepInfra 托管的推理模型
- 为脚本或程序创建一次性隔离运行环境
- 在受限网络规则下运行沙箱内命令

## 场景标签

 · 领域:LLM 基础设施/API 客户端

## 证据(README 行号)

> L1: # DeepInfra Node API Library
> L5: This library provides a simple way to interact with the DeepInfra API.
> L12: npm install deepinfra

## 星数曲线

```mermaid
xychart-beta
    title "deepinfra/deepinfra-node 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 20 --> 22
    line [21, 21]
```

2026-11-26 21 → 2026-12-25 21（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `d9a7c700bebb` · [字段定义](../../DATASET.md)*
