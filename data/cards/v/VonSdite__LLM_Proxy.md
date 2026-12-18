# VonSdite/LLM_Proxy

⭐ 77 · Python · 推送 2026-12-16 · [GitHub](https://github.com/VonSdite/LLM_Proxy) · 个人维护 · 中文 README

**自托管 LLM API 网关：统一路由、认证与观测多上游模型**

面向个人与团队的自托管 LLM API 网关，统一接入 OpenAI、Claude 与兼容上游。核心机制包括：多协议接口（OpenAI Chat Completions/Responses、Claude Messages、图片接口）与跨协议请求/响应/流式事件转换、provider/model 路由与多目标优先级故障切换、Auth Group 多 Key 调度与配额冷却、下游 API Key 与 IP 白名单访问控制、Token/延迟/费用统计界面。运行需 Python 3.12+ 与 uv，管理界面基于 Vue 3 且生产构建已随仓库提供。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多协议网关：OpenAI Chat Completions/Responses、Claude Messages、图片接口，内置跨协议转换
- 模型路由支持多目标优先级、粘滞故障切换与目标冷却
- Auth Group 多 Key 调度、并发与请求配额、429 冷却，支持 Codex OAuth
- 用量可观测：Token、缓存命中、首字延迟、TPS 与费用统计，支持 Excel 导出

## 适用场景

- 个人或团队自托管一个统一入口管理多个上游模型 API
- 为下游应用分发受控的 API Key 并限制模型权限与配额
- 集中查看各模型的请求趋势、Token 用量与费用
- 通过 Hook 定制请求/响应转换并接入 Agent 工具

## 场景标签

`模型网关` `LLM 可观测性` · 领域:Agent 开发

## 证据(README 行号)

> L5:  面向个人与团队的自托管 LLM API 网关。
> L6:  统一接入 OpenAI、Claude 与兼容上游，在一个后台完成路由、认证、转换、观测与扩展。
> L31: |**🔀 多协议网关**|同时提供 OpenAI Chat Completions、OpenAI Responses、Claude Messages 与图片接口；内置跨协议请求、响应和流式事件转换。|

## 星数曲线

```mermaid
xychart-beta
    title "VonSdite/LLM_Proxy 星数(近 7 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-25", "2026-12-03", "2026-12-09", "2026-12-18"]
    y-axis "stars" 70 --> 78
    line [71, 73, 74, 75, 76, 77, 77]
```

2026-11-19 71 → 2026-12-18 77（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `1171d630c01a` · [字段定义](../../DATASET.md)*
