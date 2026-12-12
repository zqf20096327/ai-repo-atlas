# SuperdeMan/cockpit-agent

⭐ 34 · Python · Apache-2.0 · 推送 2026-11-29 · [GitHub](https://github.com/SuperdeMan/cockpit-agent) · 个人维护 · 中文 README

**面向智能座舱的云边协同 Multi-Agent 语音助手系统**

提供云端与车机端协同的座舱 Agent 系统：端侧快路径处理车控、媒体等高频指令（离线可用），云端 Planner 将复杂请求规划为 DAG 或有界循环执行。包含 14 个领域 Agent（导航、行程、充电、车书问答、深调研等）、全双工语音（本地唤醒、流式 ASR/TTS）、座舱 HMI 与 Android 陪伴端。当前为 Phase 1 工程化 PoC，车控由模拟 VAL 验证，未接实车总线。后端以 Docker Compose 启动约 30 个服务，依赖 Python 3.11+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- LLM 只产出意图与计划，车控经确定性 Executor 与 VAL 下发
- 端侧 T0 快路径毫秒级执行车控，断网可用
- 全双工语音：本地唤醒、流式识别与合成、播报中打断、免唤醒续聊
- 14 个云端领域 Agent 以 gRPC 契约 + Manifest 声明式接入

## 适用场景

- 在座舱场景用语音一句话完成车控、导航与媒体操作
- 多日行程规划与沿途充电站编织
- 基于车辆手册的图文问答
- 商户点单等受控 MCP 工作流接入

## 场景标签

`多智能体` `语音 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L12: > 云边协同的智能座舱 AI Agent 系统。喊一声「小舟小舟」，从毫秒级车控、多日行程与补能规划、车书问答，到商户点单和分钟级深度调研，一个语音入口办完。座舱屏上是 HMI，手机上是 Android 陪伴端「小舟随行」，两个端
> L206: - **LLM**：MiMo / MiniMax / DeepSeek / 通义千问四家进程内注册表，HMI 设置页运行时热切换并持久化；每个业务帧带请求级 provider/model pin；429 与流式故障分类降级、跨厂

## 星数曲线

```mermaid
xychart-beta
    title "SuperdeMan/cockpit-agent 星数(近 8 点)"
    x-axis ["2026-11-13", "2026-11-18", "2026-11-20", "2026-12-03", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 26 --> 35
    line [27, 29, 30, 31, 32, 33, 34, 34]
```

2026-11-13 27 → 2026-12-12 34（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `53e51983c383` · [字段定义](../../DATASET.md)*
