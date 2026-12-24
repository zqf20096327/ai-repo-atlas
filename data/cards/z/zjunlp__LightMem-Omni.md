# zjunlp/LightMem-Omni

⭐ 140 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/zjunlp/LightMem-Omni) · [官网](https://lightmem-ego.zjukg.cn/) · 组织维护 · 中文 README

**智能眼镜/手机/桌面 agent 的自托管多模态记忆系统**

端到端开源系统：从 Rokid 眼镜或手机持续采集第一人称视频帧与音频，经 ASR 转录后在滚动当前记忆、短期微事件、长期情节三层结构中整合，回答问题时给出带时间戳的证据帧。提供 FastAPI 后端、React Web 界面、Android 眼镜客户端、视频上传回放与记忆编辑导入导出，另附面向桌面 CUA 的 MCP 服务器。部署依赖 Docker Compose 与一个支持视觉和嵌入的 OpenAI 兼容端点；定位为研究与演示用途。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三层记忆：当前/短期/长期，长期层由 EM²Mem（EMNLP 2026 Findings）驱动
- 带时间戳证据的多模态问答，帧、音频、ASR 转录共享统一时间线
- MCP 服务器为桌面 Computer-Using Agents 提供跨任务持久记忆
- 可插拔多 harness 平台，输入源/agent harness/模型骨干独立切换

## 适用场景

- 用智能眼镜记录一天，之后询问物品放置位置或对话内容
- 上传视频生成可检索的记忆并核查时间戳证据
- 给桌面自动化 agent 加上跨任务的长期记忆
- 作为多模态记忆算法的研究与复现平台

## 场景标签

`Agent 记忆` `多模态` · 领域:Agent 开发

## 证据(README 行号)

> L3:  An open-source, self-hostable multimodal memory system for smart glasses, phones, and desktop agents (via MCP).
> L118: - 🎥 **Always-on egocentric capture** — streams first-person camera frames and microphone audio from Rokid AI Glass
> L121: - 🔍 **Memory-grounded answers** — use timestamps to review relevant frames and, with speech recognition enabled, c

## 星数曲线

```mermaid
xychart-beta
    title "zjunlp/LightMem-Omni 星数(近 3 点)"
    x-axis ["2026-12-20", "2026-12-22", "2026-12-24"]
    y-axis "stars" 138 --> 141
    line [139, 140, 140]
```

2026-12-20 139 → 2026-12-24 140（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `0227a0186c83` · [字段定义](../../DATASET.md)*
