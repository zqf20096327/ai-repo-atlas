# Nolan0722/TRAE-Ollama-Bridge

⭐ 221 · JavaScript · MIT · 推送 2026-12-13 · [GitHub](https://github.com/Nolan0722/TRAE-Ollama-Bridge) · 个人维护 · 中文 README

**给 IDE 用户的 Ollama→OpenAI 兼容接口桥接代理**

将本地 Ollama 模型封装为 OpenAI 兼容的 /v1 接口，供 TRAE 等固定服务商、不可修改 Base URL 的 IDE 客户端接入本地模型。提供 WebUI 管理模型映射与聊天测试，支持显式桥接与透明拦截两种模式（后者通过本地 CA、hosts 与 443 端口转发接管 api.openai.com 访问）；支持流式/非流式响应、API Key 校验与 think 标签剥离。README 声明项目已停止维护（TRAE 已原生支持 Ollama），仅提供 Windows 启动脚本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 兼容 /v1 接口与模型映射管理
- 透明拦截模式：本地 CA + hosts + 443→PORT 转发
- WebUI 提供模型列表刷新、映射管理与聊天测试
- 支持连接远程 Ollama 或 LM Studio 等 OpenAI 兼容服务

## 适用场景

- 在 TRAE 等 IDE 中使用本地 Ollama 模型
- 为无法修改 Base URL 的客户端接入自定义模型
- 通过 WebUI 测试和管理模型映射

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L9:  由于在 TRAE （或其他IDE）中模型服务商被固定，无法使用本地Ollama模型或修改 Base URL。通过本项目，可让这些客户端直接与本地 Ollama 交互，绕开 IDE 限制。
> L12: 将本地 Ollama 模型包装为 OpenAI 兼容接口，用于解决在 TRAE 等 IDE 中无法自定义模型或 API Base 时的限制。

## 星数曲线

```mermaid
xychart-beta
    title "Nolan0722/TRAE-Ollama-Bridge 星数(近 5 点)"
    x-axis ["2026-12-02", "2026-12-14", "2026-12-18", "2026-12-31", "2027-01-01"]
    y-axis "stars" 219 --> 223
    line [220, 221, 222, 221, 221]
```

2026-12-02 220 → 2027-01-01 221（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `60c80b576d6f` · [字段定义](../../DATASET.md)*
