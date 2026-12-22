# Foxnet-Lab/aiope

⭐ 11 · Kotlin · NOASSERTION · 推送 2026-12-17 · [GitHub](https://github.com/Foxnet-Lab/aiope) · [官网](https://foxnet.live) · 组织维护

**Android 端 70+ 工具的开源 AI Agent：终端/语音/浏览器/SSH/RAG**

运行在 Android 手机上的 AI Agent 应用，内置 73 个工具：proot Alpine Linux 终端、浏览器自动化、SSH 服务器管理、局域网扫描、HTTP 文件服务器、设备端视觉（RT-DETR 目标检测与 YuNet+ArcFace 人脸识别）、SQLite 向量库 RAG、动态 Compose UI、MCP、多 Agent DAG 管线与定时任务。Agent 循环在本机执行，每轮最多 140 次工具调用。采用 BYOK 模式接入任意 OpenAI 兼容 API，数据存储在本机、无遥测、不依赖 Google Play Services。许可证为 BSL 1.1，分发形式为 APK 下载。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 73 工具的本机 Agent 循环，每轮最多 140 次工具调用
- proot Alpine Linux 终端与 SSH 远程服务器管理
- 设备端视觉（目标检测与人脸识别）与设备端 RAG/嵌入
- BYOK 接入任意 OpenAI 兼容 API，支持按任务模型路由

## 适用场景

- 在手机上用语音或文字让 Agent 代为发短信、加日历、设闹钟
- 远程管理服务器并通过 SSH 驱动远端浏览器
- 在本机对个人 PDF 文档做知识库问答
- 让 Agent 自主写代码、在终端运行并修复错误

## 场景标签

`AI 助手` `多智能体` `浏览器自动化` `文档问答` · 领域:Agent 开发

## 证据(README 行号)

> L23: Most AI apps can only answer questions. AIOPE actually *does things* on your phone. Ask it to text a friend, add an
> L29: For power users and developers, AIOPE goes much deeper: a fully autonomous agent with 73 tools, a complete Linux te
> L60: |**Model-agnostic**|Any OpenAI-compatible API; per-task model routing; BYOK|

## 星数曲线

```mermaid
xychart-beta
    title "Foxnet-Lab/aiope 星数(近 3 点)"
    x-axis ["2026-12-06", "2026-12-19", "2026-12-22"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-12-06 10 → 2026-12-22 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `5221e2fccf10` · [字段定义](../../DATASET.md)*
