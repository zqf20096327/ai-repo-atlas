# VonSdite/LLM_Proxy

⭐ 77 · Python · 推送 2026-12-30 · [GitHub](https://github.com/VonSdite/LLM_Proxy) · 个人维护 · 中文 README

**面向个人与团队的自托管 LLM API 网关**

以 Python 3.12 + Vue 3 实现的自托管 LLM API 网关：统一接入 OpenAI、Claude 与兼容上游，在一个后台完成路由、认证、转换、观测与扩展。提供多协议接口（Chat Completions、Responses、Claude Messages、图片接口）及跨协议请求/响应/流式事件转换、凭据池与 OAuth、下游 API Key 访问控制、用量统计与 Hook/页面扩展机制。运行需 uv 与上游 API Key，生产前端构建产物已含于仓库，运行服务无需 Node.js。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多协议网关：OpenAI Chat Completions、Responses、Claude Messages 与图片接口，内置跨协议转换
- 模型路由：provider/model 路由、自定义模型映射、多目标优先级与粘滞故障切换
- 凭据池与 OAuth：多 Key 调度、并发配额、429 冷却、Codex OAuth 账号切换
- 用量可观测：请求趋势、Token、缓存命中、首字延迟、TPS 与费用统计，支持 Excel 导出

## 适用场景

- 为个人或团队把多个上游模型统一到一个入口和后台管理
- 给下游用户分发受配额与权限控制的 API Key
- 将 OpenAI 格式请求转换为 Claude Messages 等其他协议
- 统计与审计各模型的 Token 用量与请求成本

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5:  面向个人与团队的自托管 LLM API 网关。
> L6:  统一接入 OpenAI、Claude 与兼容上游，在一个后台完成路由、认证、转换、观测与扩展。

## 星数曲线

```mermaid
xychart-beta
    title "VonSdite/LLM_Proxy 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-09", "2027-01-01"]
    y-axis "stars" 75 --> 78
    line [76, 77, 77]
```

2026-12-03 76 → 2027-01-01 77（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `312a224ffecd` · [字段定义](../../DATASET.md)*
