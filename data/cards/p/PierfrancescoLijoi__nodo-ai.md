# PierfrancescoLijoi/nodo-ai

⭐ 3 · Python · MIT · 推送 2026-12-04 · [GitHub](https://github.com/PierfrancescoLijoi/nodo-ai) · [官网](https://github.com/PierfrancescoLijoi/nodo-ai/blob/main/docs/media/nodo-demo.mp4) · 个人维护

**本地优先的会议与文档记忆：录制、转录并给出带出处引用的问答**

NODO 录制或导入会议与文档，生成带说话人标签的时间戳转录，抽取决策、行动与主题，构建时序知识图谱，并以可验证的片段引用回答问题。检索路径先按所有权/ACL 过滤，再融合词法、向量与图谱检索，应用层校验引用与可答性，不可答时返回 UNANSWERABLE。本地引擎为产品主体，绑定 loopback，用 SQLite/faster-whisper/Qwen3 替代全部 Azure 适配；另有 Terraform 定义的 Azure 部署，但作者声明尚未在真实订阅上认证。录制前需用户确认，并支持导出、备份与删除。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 带片段级引用的接地问答，含 UNANSWERABLE 判定
- 本地引擎完全离线运行（faster-whisper 转录、llama.cpp 跑 Qwen3 4B）
- 时序知识图谱含替换与矛盾关系，推断结果需人工审核
- 暴露 loopback-only HTTP API 与只读 MCP 服务器

## 适用场景

- 离线记录会议并按时间戳引用回溯原话
- 导入多格式文档后追问并核对出处
- 本地处理敏感会议记录，数据不出本机

## 场景标签

`知识库管理` `知识图谱` `RAG` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L5: NODO records or imports meetings and documents, produces speaker-aware transcripts, extracts
> L49: |Grounded answers|Combines ACL-filtered lexical, vector and graph retrieval across meetings and imported Sources. A
> L220: The local engine is the primary product. It exposes the same `/v1` API as the cloud design but binds

## 星数曲线

```mermaid
xychart-beta
    title "PierfrancescoLijoi/nodo-ai 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-07"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-03 3 → 2026-12-07 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `f5c3660cb809` · [字段定义](../../DATASET.md)*
