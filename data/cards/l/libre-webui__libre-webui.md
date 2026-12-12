# libre-webui/libre-webui

⭐ 119 · TypeScript · Apache-2.0 · 推送 2026-12-11 · [GitHub](https://github.com/libre-webui/libre-webui) · [官网](https://librewebui.org) · 组织维护

**自托管本地优先的 AI 工作台：聊天、知识库与隔离代理任务**

自托管的 AI 工作空间，用户可连接本地或云端模型进行聊天，对本地文档做混合检索问答，生成 HTML/SVG/代码等工件，并在隔离的 Work 沙箱（文件、终端、浏览器预览）中运行模型驱动的任务。默认本地路径为 Ollama，无需云账号即可本地推理；同时提供插件化的云端 provider 接入、OpenAI 兼容 API、多用户账号体系与部署形态（npm/Docker/Kubernetes/Helm/桌面客户端）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 Ollama 做本地推理，无遥测、无需云账号
- Work 任务提供持久化隔离沙箱：文件、终端、diff、浏览器预览
- 聊天、图像、视频、嵌入、语音的多 provider 插件层
- OpenAI 兼容 /v1 API 与多种部署形态（npm/Docker/K8s/Helm/桌面端）

## 适用场景

- 在家用或服务器上自托管聊天与私有文档问答
- 给代理任务一个隔离沙箱环境执行文件与命令操作
- 团队内多用户共享模型、知识与日历等资源

## 场景标签

`聊天机器人` `文档问答` · 领域:对话与助手

## 证据(README 行号)

> L5: Chat with local or cloud models, search your documents, create artifacts, and run
> L35: Libre WebUI is a self-hosted AI workspace for people who want control over
> L113: |**Local inference**|Ollama support with no required cloud account|

## 星数曲线

```mermaid
xychart-beta
    title "libre-webui/libre-webui 星数(近 15 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-26", "2026-11-27", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-12"]
    y-axis "stars" 102 --> 120
    line [103, 104, 106, 107, 106, 108, 109, 110, 112, 113, 114, 116, 117, 118, 119]
```

2026-11-13 103 → 2026-12-12 119（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `ef3634544a81` · [字段定义](../../DATASET.md)*
