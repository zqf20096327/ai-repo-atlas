# VonSdite/LLM_Proxy

⭐ 77 · Python · 推送 2027-01-01 · [GitHub](https://github.com/VonSdite/LLM_Proxy) · 个人维护 · 中文 README

**自托管 LLM API 网关：统一接入多上游并提供路由认证与观测**

面向个人与团队的 Python 3.12+ 自托管 LLM API 网关，将 OpenAI、Claude 及兼容上游收敛到一个入口。提供多协议接口（Chat Completions、Responses、Claude Messages、图片）与跨协议请求/响应/流式转换，支持模型路由与映射、凭据池与 OAuth、下游 API Key 访问控制与配额、用量统计（Token、延迟、TPS、费用）以及 Hook 与管理端扩展。管理界面基于 Vue 3，构建产物随仓库提供，运行服务无需 Node.js。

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

- 多协议网关：OpenAI Chat Completions、Responses、Claude Messages 与图片接口，内置跨协议转换
- 模型路由：provider/model 路由、模型映射、多目标优先级、粘滞故障切换与目标冷却
- 凭据池与 OAuth：多 Key 调度、并发配额、429 冷却、Codex OAuth 账号切换
- 用量可观测：请求趋势、Token、缓存命中、首字延迟、TPS 与费用统计，支持 Excel 导出

## 适用场景

- 把多个上游模型统一到一个 API 入口供团队调用
- 为下游用户管理 API Key、模型权限与用量配额
- 统计各模型的 Token 用量、延迟与费用

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5:  面向个人与团队的自托管 LLM API 网关。
> L31: |**🔀 多协议网关**|同时提供 OpenAI Chat Completions、OpenAI Responses、Claude Messages 与图片接口；内置跨协议请求、响应和流式事件转换。|

## 星数曲线

```mermaid
xychart-beta
    title "VonSdite/LLM_Proxy 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-09", "2027-01-02"]
    y-axis "stars" 75 --> 78
    line [76, 77, 77]
```

2026-12-04 76 → 2027-01-02 77（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `521e4de7c0ef` · [字段定义](../../DATASET.md)*
