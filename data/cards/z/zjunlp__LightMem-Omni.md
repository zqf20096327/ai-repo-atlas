# zjunlp/LightMem-Omni

⭐ 139 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/zjunlp/LightMem-Omni) · [官网](https://lightmem-ego.zjukg.cn/) · 组织维护 · 中文 README

**智能眼镜/手机/桌面 agent 的可自托管多模态记忆系统**

端到端多模态记忆系统：从 Rokid 眼镜或手机持续采集第一人称视频帧与音频，生成统一时间轴（帧、音频、ASR 转写），维护当前/短期/长期三层记忆，回答附带时间戳证据。提供 Web 工作台用于记忆浏览、带版本回滚的编辑、JSON/TXT 导入导出；通过 MCP server 为桌面 Computer-Using Agents 提供跨任务记忆。最小 Docker 部署仅 CPU；视觉检索与本地 Qwen 为可选附加项，需 NVIDIA GPU。需自备 OpenAI 兼容 VLM 与 embedding 端点。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三层记忆架构（当前/短期/长期），答案附带时间戳视觉与转写证据
- MCP server（stdio/streamable-http）为桌面 CUA 提供持久跨任务记忆
- 可插拔 multi-harness 平台，输入源/agent/模型可独立切换
- 可全离线自托管：媒体与记忆留在本机，可指向本地 VLM/embedding/WhisperX

## 适用场景

- 戴眼镜时提问找回看到的物品位置（对象查找）
- 回忆当天对话内容并生成日程摘要
- 为桌面 agent 挂载可验证的长期记忆
- 研究者复现多模态记忆论文基准（EgoLifeQA、Video-MME 等）

## 场景标签

`Agent 记忆` `多模态` · 领域:Agent 开发

## 证据(README 行号)

> L3:  An open-source, self-hostable multimodal memory system for smart glasses, phones, and desktop agents (via MCP).
> L83: - 🔌 **MCP server for Computer-Using Agents (CUAs)** — ships a lightweight Model Context Protocol (`stdio` / `stream
> L102: - **Run the interactive LightMem-Ego system**: follow Docker (recommended) or Building from source below.

## 星数曲线

```mermaid
xychart-beta
    title "zjunlp/LightMem-Omni 星数(近 2 点)"
    x-axis ["2026-12-20", "2026-12-21"]
    y-axis "stars" 138 --> 140
    line [139, 139]
```

2026-12-20 139 → 2026-12-21 139（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `231c2db91550` · [字段定义](../../DATASET.md)*
