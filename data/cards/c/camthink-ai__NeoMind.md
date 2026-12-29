# camthink-ai/NeoMind

⭐ 72 · Rust · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/camthink-ai/NeoMind) · [官网](https://www.camthink.ai/product/neomind/) · 组织维护 · 中文 README

**在自有边缘硬件上离线运行 AI Agent 的 IoT 平台**

单二进制 Rust 边缘 AI/IoT 平台：内置 MQTT broker（mTLS）、redb 时序存储、规则引擎、实时仪表盘与进程隔离扩展，宣称无需 Postgres/Mosquitto/Docker 即可运行。AI 部分提供本地 LLM/VLM 推理后端（llama.cpp 自举下载、CUDA/Jetson 构建、Rockchip NPU 专用 server），支持自然语言设备控制、@ 实体提及、/ 技能与自主 Agent，附 KV-cache 复用架构与 6,330 次确定性评测数据。提供桌面安装包、一键安装脚本、Docker 镜像与源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单二进制内置 MQTT broker、redb 时序存储与离线 Web UI
- 本地 LLM/VLM 后端：llama.cpp、CUDA/Jetson、Rockchip RKNN NPU（neomind-rkllm-server）
- 自然语言设备控制与 @ 实体提及、/ 技能、自主调度 Agent
- 扩展以隔离 OS 进程运行，带能力权限与 evidence ladder 反馈

## 适用场景

- 在 Jetson/Rockchip 等边缘设备上离线管理 IoT 设备并由 AI 控制设备
- 为传感器数据搭建规则引擎与实时仪表盘
- 通过自然语言查询摄像头画面并触发告警（飞书/钉钉/Slack 等 7 通道）

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5:  A single-binary Rust Edge AI &amp; IoT platform — embedded MQTT broker, <code>redb</code> time-series store, local 
> L86: |**AI Agents &amp; Multimodal Chat**|Natural-language device control, image upload &amp; camera analysis, typed `@`
> L87: |**Device Onboarding &amp; Control**|Embedded MQTT broker (mTLS) + External MQTT connectors, HTTP/Webhook (tolerant

## 星数曲线

```mermaid
xychart-beta
    title "camthink-ai/NeoMind 星数(近 3 点)"
    x-axis ["2026-12-26", "2026-12-28", "2026-12-29"]
    y-axis "stars" 70 --> 73
    line [71, 72, 72]
```

2026-12-26 71 → 2026-12-29 72（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `e15671114109` · [字段定义](../../DATASET.md)*
