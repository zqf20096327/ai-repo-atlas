# zjunlp/LightMem-Omni

⭐ 140 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/zjunlp/LightMem-Omni) · [官网](https://lightmem-ego.zjukg.cn/) · 组织维护 · 中文 README

**为智能眼镜与桌面 agent 提供自托管多模态长期记忆系统**

面向 Rokid 智能眼镜、手机与桌面 agent 的端到端多模态记忆系统：流式采集第一人称相机帧与音频，构建当前/短期/长期三层记忆与统一时间线，回答附带带时间戳的视觉与转写证据。提供 Web 工作区支持记忆图查看、版本化编辑与回滚、JSON/TXT 导入导出；附带 MCP 服务器为桌面 CUA agent 提供跨任务记忆。最小部署为 CPU Docker 且零本地权重，需配置 OpenAI 兼容 VLM 端点与文本嵌入，ASR 为可选。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三层记忆架构：当前滚动记忆、短期微事件、长期情节/例程/偏好
- 回答附带带时间戳的视觉与转写证据
- MCP 服务器为桌面 Computer-Using Agents 提供持久跨任务记忆
- 可插拔 multi-harness 平台，输入源/agent 框架/模型骨干解耦

## 适用场景

- 通过眼镜或网页询问当天所见所闻并获取证据
- 为桌面 agent 接入持久长期记忆
- 复现 EgoLifeQA、Video-MME 等论文基准

## 场景标签

`Agent 记忆` `多模态` · 领域:Agent 开发

## 证据(README 行号)

> L3:  An open-source, self-hostable multimodal memory system for smart glasses, phones, and desktop agents (via MCP).
> L76: - 🧠 **Three-tier memory** — a rolling *current* memory, *short-term* micro-events, and consolidated *long-term* epi
> L82: - 🧩 **Pluggable multi-harness platform** — decouples input sources (glasses, browser, videos), agent harnesses, and

## 星数曲线

```mermaid
xychart-beta
    title "zjunlp/LightMem-Omni 星数(近 3 点)"
    x-axis ["2026-12-20", "2026-12-22", "2026-12-23"]
    y-axis "stars" 138 --> 141
    line [139, 140, 140]
```

2026-12-20 139 → 2026-12-23 140（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `c82654aa8eb5` · [字段定义](../../DATASET.md)*
