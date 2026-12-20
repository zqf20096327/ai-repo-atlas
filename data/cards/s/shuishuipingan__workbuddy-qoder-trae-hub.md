# shuishuipingan/workbuddy-qoder-trae-hub

⭐ 21 · Python · NOASSERTION · 推送 2026-11-24 · [GitHub](https://github.com/shuishuipingan/workbuddy-qoder-trae-hub) · [官网](https://wqt-hub-eybpg15659n.qoder.zone) · 个人维护 · 中文 README

**三引擎融合 API 网关：一端口一 Key 接入并自动选路**

以单个 Python 进程同时运行 WorkBuddy、Qoder、Trae 三个引擎，在 8817 端口对外提供 OpenAI Chat/Responses 与 Anthropic Messages 兼容接口（含 SSE 流式）。合并 Key 按模型/区域自动选路，遇 401/429/502/503/504 时跨引擎故障转移，并支持按模型/引擎设置 Key 作用域。内置 React 面板管理账号池签到与积分、模型清单、请求流水、网关 Key、数据指标与一键更新。MIT 许可，支持 Compose 从源码构建 Docker 镜像。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单进程运行三引擎，一个端口统一对外
- 合并 Key 按模型/区域自动选路，出错码跨引擎故障转移
- 兼容 OpenAI 与 Anthropic 接口格式（SSE 流式）
- React 面板：账号池、指标、请求流水、网关 Key 管理

## 适用场景

- 用一把合并 Key 统一管理多个引擎账号的调用
- 某引擎限流或不可用时自动切换到其他引擎
- 通过面板监控请求数据与账号积分状态

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: 一个 Python 进程运行三家引擎，通过一个面板和一把合并 Key 接入 OpenAI / Anthropic 兼容接口。
> L14: python -m hub.server --host 127.0.0.1

## 星数曲线

```mermaid
xychart-beta
    title "shuishuipingan/workbuddy-qoder-trae-hub 星数(近 5 点)"
    x-axis ["2026-11-21", "2026-11-23", "2026-11-25", "2026-12-02", "2026-12-20"]
    y-axis "stars" 15 --> 22
    line [16, 18, 20, 21, 21]
```

2026-11-21 16 → 2026-12-20 21（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `ebcc0fa84ec5` · [字段定义](../../DATASET.md)*
