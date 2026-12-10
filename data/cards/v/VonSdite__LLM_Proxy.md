# VonSdite/LLM_Proxy

⭐ 77 · Python · 推送 2026-12-07 · [GitHub](https://github.com/VonSdite/LLM_Proxy) · 个人维护 · 中文 README

**面向个人与团队的自托管 LLM API 网关**

自托管 LLM API 网关，将 OpenAI、Claude 与兼容上游统一到一个入口，在管理后台完成路由、认证、协议转换与观测。提供多协议端点（Chat Completions、Responses、Claude Messages、图片接口）及跨协议请求/响应/流式事件转换；支持多目标优先级路由、故障切换、凭据池与 OAuth、下游 API Key 与配额控制、Token 用量与延迟统计。要求 Python 3.12+ 与 uv，通过 git clone 源码方式运行，管理界面基于 Vue 3 且构建产物已内置。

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

- 同时提供 OpenAI Chat Completions、Responses、Claude Messages 与图片接口，内置跨协议流式转换
- 凭据池支持多 Key 调度、并发/请求配额与 429 冷却，含 Codex OAuth 管理
- 用量观测覆盖请求趋势、Token、缓存命中、首字延迟、TPS 与费用，支持 Excel 导出
- 通过 Hook 与页面注册表扩展请求/响应处理与管理端

## 适用场景

- 把多个上游模型统一到一个入口供团队调用
- 为下游用户分发带配额与模型权限的 API Key
- 统计各模型的 Token 用量、延迟与费用
- 在 OpenAI 与 Claude 协议之间做请求转换

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5:  面向个人与团队的自托管 LLM API 网关。
> L6:  统一接入 OpenAI、Claude 与兼容上游，在一个后台完成路由、认证、转换、观测与扩展。

## 星数曲线

```mermaid
xychart-beta
    title "VonSdite/LLM_Proxy 星数(近 10 点)"
    x-axis ["2026-11-11", "2026-11-13", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-25", "2026-12-03", "2026-12-09", "2026-12-10"]
    y-axis "stars" 53 --> 79
    line [55, 56, 57, 71, 73, 74, 75, 76, 77, 77]
```

2026-11-11 55 → 2026-12-10 77（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `021858b77b69` · [字段定义](../../DATASET.md)*
