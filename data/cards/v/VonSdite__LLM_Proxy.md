# VonSdite/LLM_Proxy

⭐ 76 · Python · 推送 2026-12-04 · [GitHub](https://github.com/VonSdite/LLM_Proxy) · 个人维护 · 中文 README

**面向个人与团队的自托管 LLM API 网关**

以 Python 3.12+ 实现的自托管 LLM API 网关，统一接入 OpenAI、Claude 与兼容上游，内置跨协议请求、响应和流式事件转换。支持 provider/model 路由、自定义模型映射、多目标优先级与故障切换；Auth Group 提供多 Key 调度与配额；提供下游 API Key、IP 白名单等访问控制及用量统计后台。管理界面基于 Vue 3，生产构建资源已随仓库提供，运行服务无需 Node.js。需自备上游 API Key。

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

- 提供 OpenAI Chat Completions、Responses、Claude Messages 与图片接口的多协议网关，内置跨协议与流式事件转换
- Auth Group 凭据池：多 Key 调度、并发与请求配额、429 冷却，并支持 Codex OAuth 认证文件管理
- 访问控制与用量观测：下游 API Key、IP 白名单、Token/费用统计、首字延迟与 TPS 指标
- 通过 Hook 与页面注册表扩展管理端，可集中维护 Claude、Codex、opencode、Hermes 的本机或 SSH 配置

## 适用场景

- 为个人或团队把多个 LLM 上游统一到一个入口做路由和认证
- 在管理后台查看 Token 用量、上游成功率与费用等统计数据
- 为 Claude、Codex 等 Agent 集中维护本机或 SSH 配置

## 场景标签

`模型网关` `LLM 可观测性` · 领域:Agent 开发

## 证据(README 行号)

> L5:  面向个人与团队的自托管 LLM API 网关。
> L31: |**🔀 多协议网关**|同时提供 OpenAI Chat Completions、OpenAI Responses、Claude Messages 与图片接口；内置跨协议请求、响应和流式事件转换。|

## 星数曲线

```mermaid
xychart-beta
    title "VonSdite/LLM_Proxy 星数(近 11 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-13", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-25", "2026-12-03", "2026-12-06"]
    y-axis "stars" 48 --> 78
    line [50, 54, 55, 56, 57, 71, 73, 74, 75, 76, 76]
```

2026-11-06 50 → 2026-12-06 76（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `efb5a4ad8283` · [字段定义](../../DATASET.md)*
