# zjunlp/LightMem-Omni

⭐ 144 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/zjunlp/LightMem-Omni) · [官网](https://lightmem-ego.zjukg.cn/) · 组织维护 · 中文 README

**为智能眼镜/桌面代理等多模态流提供自托管结构化记忆系统**

FastAPI 后端 + React Web UI 的多模态记忆平台，将持续的视频、音频、屏幕操作流转换为可查询的三层记忆（当前上下文、30 秒短期微事件、长期情景与语义图），回答附带时间戳与可视化证据，支持记忆图的查看、编辑、版本回滚与 JSON/TXT 导入导出。Docker Compose 一键部署，需一个支持视觉与文本嵌入的 OpenAI 兼容 API；提供 Rokid 眼镜 Android 客户端、CUA MCP Server，可用于眼镜、桌面代理、车载与监控场景。MIT 许可，面向研究演示用途。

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

- 三层记忆架构：当前上下文、30 秒短期事件、长期情景/语义图
- 回答返回时间戳与可视化证据，可对照源流验证
- 可插拔平台：输入源、agent harness、模型骨干解耦
- 可编辑记忆工作台：版本化修改与回滚，JSON/TXT 导入导出

## 适用场景

- 让智能眼镜记录日常并回答'我的徽章放哪了'之类问题
- 为桌面 CUA 代理提供跨任务的长期记忆
- 对监控摄像头流做带时间戳证据的问答
- 上传录制视频构建记忆并做回放问答

## 场景标签

`Agent 记忆` `多模态` · 领域:Agent 开发

## 证据(README 行号)

> L58: Text memory systems only know what you typed, live assistants only see the current frame, and video tools only let 
> L63: - **One pluggable platform for products & research** — decouples input sources, agent harnesses, and model backbone
> L97: Bring up the basic web frontend and backend with **Docker Compose v2+** and one OpenAI-compatible API endpoint supp

## 星数曲线

```mermaid
xychart-beta
    title "zjunlp/LightMem-Omni 星数(近 5 点)"
    x-axis ["2026-12-20", "2026-12-22", "2026-12-25", "2026-12-30", "2027-01-02"]
    y-axis "stars" 138 --> 144
    line [139, 140, 141, 143, 143]
```

2026-12-20 139 → 2027-01-02 143（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `1d17f61489c8` · [字段定义](../../DATASET.md)*
