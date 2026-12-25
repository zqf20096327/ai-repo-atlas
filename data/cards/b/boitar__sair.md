# boitar/sair

⭐ 56 · JavaScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/boitar/sair) · 个人维护 · 中文 README

**为国行 Apple 智能替换底层大模型的代理重写插件**

SAIR 是面向 Surge、Loon、Stash、Shadowrocket、Quantumult X 与 Egern 的请求重写插件/模组：利用本地 MITM 与双阶段脚本，把国行 Apple 智能发往通义千问网关的请求转接为 OpenAI /v1/chat/completions 格式，并将上游响应重写为原生 27 级 SSE 事件流回传系统。覆盖写作工具、Siri 问答、视觉智能三大场景，支持按场景超时、官方回退、Safari Web 控制台调参。限制：仅支持 iOS 27.3（24C69），27.3.1+ 因证书校验机制不可用，且只兼容 OpenAI 格式上游。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 将 Apple 智能请求转接为 OpenAI 兼容 /v1/chat/completions 并重写响应为 27 级 SSE 事件流
- 覆盖写作工具、Siri 问答、视觉智能三大场景，保留原生 UI 动效
- 提供 6 大客户端一键安装 URL Scheme 与 Safari Web 可视化控制台
- 支持场景级超时、官方千问回退与 OpenAI GPT-5/o 系列参数自适应

## 适用场景

- 让国行 Apple 智能的写作工具和 Siri 使用自己选择的模型和 API Key
- 用支持图像输入的模型驱动视觉智能识图
- 通过 Safari 控制台在手机上直接切换模型服务商预设

## 场景标签

`AI 写作` `聊天机器人` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L40: **SAIR** 本质上是一个面向主流代理客户端的**国行 Apple 智能请求重写与响应适配插件 / 模组**（而非网络层路由器）。
> L43: 1. **请求拦截与协议转接**：捕获 Apple 智能发出的上下文、系统提示词与相机控制多模态图像，转换为标准的 OpenAI `/v1/chat/completions` 请求并转接至你指定的大模型 API；
> L46: 配置启用后，系统级**写作工具**、**Siri 智能问答**和**视觉智能相机**依然保持 100% 的原生系统交互与视觉动效，但底层大模型已完全透明替换为你偏好的 OpenAI、Gemini、Claude、DeepSeek、聚

## 星数曲线

```mermaid
xychart-beta
    title "boitar/sair 星数(近 10 点)"
    x-axis ["2026-11-26", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25"]
    y-axis "stars" 0 --> 61
    line [5, 6, 10, 41, 48, 51, 52, 54, 56, 56]
```

2026-11-26 5 → 2026-12-25 56（+51）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `977bbf77b9c1` · [字段定义](../../DATASET.md)*
