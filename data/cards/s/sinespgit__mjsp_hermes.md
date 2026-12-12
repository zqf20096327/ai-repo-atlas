# sinespgit/mjsp_hermes

⭐ 3 · Python · AGPL-3.0 · 推送 2026-12-11 · [GitHub](https://github.com/sinespgit/mjsp_hermes) · [官网](https://sinespgit.github.io/mjsp_hermes) · 组织维护

**给应急呼叫中心：实时 VoIP 通话转写并提取关键信息**

巴西司法与公共安全部在 Startup.gov 计划下开发的紧急呼叫辅助系统，以 monorepo 组织：voip_server 通过 AMI 对接 Asterisk 并切分实时音频；backend 提供 REST API，将音频送入推理服务完成实时转写并提取分类与关键信息；frontend 为 Django 编写的演示性前端，经 websocket 展示转写与事件并用 Leaflet.js+Nominatim 地理编码。架构与 PBX 平台解耦，生产环境由 Contact Center 平台消费 Hermes API。桌面测试运行需 Docker、NVIDIA Container Toolkit、≥6GB VRAM GPU 与 ≥16GB 内存。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 实时通话音频转写并提取分类与关键信息
- 通过 AMI 与 MixMonitor 录音对接 Asterisk，支持本地或云端转写
- REST API 架构与 PBX 平台解耦，可接入开放或专有电话方案
- docker-compose 编排的多容器后端部署

## 适用场景

- 应急呼叫中心自动转写来电并辅助填写工单表单
- 通过 Hermes API 集成到自有 Contact Center 平台
- 在桌面环境以 GPU 推理服务器做功能测试与转写演示

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L5: Desenvolvido no âmbito do programa **Startup.gov**, fruto de uma parceria estratégica entre o Ministério da Justiça 
> L52: Core do sistema Hermes. Camada de backend com API REST, responsável por disponibilizaar as informações ao frontend,

## 星数曲线

```mermaid
xychart-beta
    title "sinespgit/mjsp_hermes 星数(近 2 点)"
    x-axis ["2026-12-06", "2026-12-12"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-06 3 → 2026-12-12 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `aa829863ea97` · [字段定义](../../DATASET.md)*
