# VonSdite/LLM_Proxy

⭐ 76 · Python · 推送 2026-11-26 · [GitHub](https://github.com/VonSdite/LLM_Proxy) · 个人维护 · 中文 README

**给个人与团队的自托管 LLM API 网关**

以 Python 实现的自托管 LLM API 网关，将多个上游统一到一个入口：同时提供 OpenAI Chat Completions、OpenAI Responses、Claude Messages 与图片接口，并在网关内做跨协议请求、响应和流式事件转换。路由层支持 provider/model 路由、模型映射、多目标优先级与故障切换；凭据池提供多 Key 调度、配额与 429 冷却；下游提供 API Key、权限、IP 白名单与用量统计界面。需 Python 3.12+ 与 uv，管理界面基于 Vue 3，生产构建资源已内置于仓库。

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

- 同时提供 OpenAI 与 Claude 协议接口并内置跨协议转换
- provider/model 路由、模型映射、多目标优先级与故障切换
- Auth Group 多 Key 调度、配额与 429 冷却，Codex OAuth 认证文件管理
- 用量可观测面板：Token、成功率、首字延迟、TPS 与费用，支持 Excel 导出

## 适用场景

- 把多个上游模型统一到一个 API 入口并按模型名路由
- 给团队分发下游 API Key 并控制权限、配额与 IP 白名单
- 统计各上游请求量、延迟与费用
- 通过 Hook 自定义请求响应或集中维护 Claude/Codex 的本机配置

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5:  面向个人与团队的自托管 LLM API 网关。
> L6:  统一接入 OpenAI、Claude 与兼容上游，在一个后台完成路由、认证、转换、观测与扩展。
> L31: |**🔀 多协议网关**|同时提供 OpenAI Chat Completions、OpenAI Responses、Claude Messages 与图片接口；内置跨协议请求、响应和流式事件转换。|

## 星数曲线

```mermaid
xychart-beta
    title "VonSdite/LLM_Proxy 星数(近 11 点)"
    x-axis ["2026-11-01", "2026-11-08", "2026-11-10", "2026-11-13", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-25", "2026-12-03", "2026-12-04"]
    y-axis "stars" 48 --> 78
    line [50, 54, 55, 56, 57, 71, 73, 74, 75, 76, 76]
```

2026-11-01 50 → 2026-12-04 76（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `28081a5dcdcd` · [字段定义](../../DATASET.md)*
