# WelliJohn/AI-Mate

⭐ 7 · Python · NOASSERTION · 推送 2026-12-08 · [GitHub](https://github.com/WelliJohn/AI-Mate) · [官网](https://github.com/WelliJohn/AI-Mate/releases) · 组织维护 · 中文 README

**本地优先桌面 AI 工作台：对话、Agent 与办公文档生成**

基于 Electron 的本地优先桌面应用，将多模型对话、Agent 工具调用、办公文档（Word/PPT/Excel/PDF）生成、会议纪要转写、文生视频、工作流与定时任务集成于单一客户端。直连 13 套厂商模板或任意 OpenAI 兼容端点，API Key 经系统密钥箱加密，数据留存本机；可选自托管 Spring Boot 网关供团队统一管控。采用 Open Core 架构：核心 Apache 2.0，集群管控、多租户等为商业闭源插件。macOS/Windows 双平台提供安装包与源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 13 套厂商模板 + Ollama + 自定义 OpenAI 兼容端点，SSE 流式输出
- Agent 编排引擎：任务拆解、工具调用、deny/allow/ask 三级权限与本地沙箱
- 会议纪要（5 种 ASR 服务）与文生视频（通义万相/火山 Seedance）
- API Key 经 Electron safeStorage 加密，会话与审计数据全部本机保存

## 适用场景

- 隐私敏感场景下本地运行对话与办公文档生成
- 录音或上传音频自动生成会议纪要
- 搭建定时任务与工作流自动化 Agent 流程
- 小团队自托管网关统一管理模型 Key 与出口

## 场景标签

`AI 助手` `模型网关` `工作流自动化` `视频生成` · 领域:Agent 开发

## 证据(README 行号)

> L7: 把大模型对话、AI Agent、办公文档生产、工作流自动化装进一个本地优先（local-first）的桌面应用。
> L129: 不只是聊天。内置 Agent 编排引擎，可自主拆解任务、调用工具、读写工作区文件、生成办公文档，

## 星数曲线

```mermaid
xychart-beta
    title "WelliJohn/AI-Mate 星数(近 6 点)"
    x-axis ["2026-12-09", "2026-12-13", "2026-12-15", "2026-12-22", "2026-12-26", "2026-12-27"]
    y-axis "stars" 2 --> 8
    line [3, 4, 5, 6, 7, 7]
```

2026-12-09 3 → 2026-12-27 7（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `46a1cd6f9a3f` · [字段定义](../../DATASET.md)*
