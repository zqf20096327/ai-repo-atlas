# Kitware/vtk-prompt

⭐ 14 · Python · MIT · 推送 2026-11-13 · [GitHub](https://github.com/Kitware/vtk-prompt) · 组织维护

**用自然语言生成 VTK 可视化代码的 CLI 与 Web UI**

Kitware 出品的命令行工具与 Web 界面，通过 LLM（Anthropic Claude、OpenAI、NVIDIA NIM、Gemini、本地模型）将自然语言描述转换为 VTK 可视化 Python 代码并实时渲染。支持 vtk-mcp MCP 服务器提供 VTK 文档语义检索、类 API 查询与生成代码的 API 校验；提供 token 用量与成本跟踪、YAML 自定义提示文件、Python API 集成。安装途径包括 pip/uv 与 Docker compose 部署，可选 Google 登录为每用户隔离配置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- CLI、Web UI 与 Python API 三种使用方式，生成代码实时渲染
- 经 vtk-mcp 进行 VTK 文档语义检索与生成代码 API 校验
- 支持 Anthropic/OpenAI/NIM/Gemini 及 OpenAI 兼容本地模型端点
- token 用量与成本实时跟踪，YAML 提示文件配置模型参数

## 适用场景

- 用一句自然语言生成 VTK 可视化场景代码
- 科研可视化代码的快速原型与实时预览
- 通过自定义提示文件按团队规范生成 VTK 代码

## 场景标签

`代码生成` `科研工具` · 领域:编码与开发

## 证据(README 行号)

> L8: A command-line interface and web-based UI for generating VTK visualization code
> L18: - Interactive web UI with live VTK rendering
> L148: code = client.generate_code("Create a red sphere")

## 星数曲线

```mermaid
xychart-beta
    title "Kitware/vtk-prompt 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-01"]
    y-axis "stars" 13 --> 15
    line [14, 14]
```

2026-12-03 14 → 2027-01-01 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `1c235f997467` · [字段定义](../../DATASET.md)*
