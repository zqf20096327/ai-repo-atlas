# VonSdite/LLM_Proxy

⭐ 77 · Python · 推送 2026-12-30 · [GitHub](https://github.com/VonSdite/LLM_Proxy) · 个人维护 · 中文 README

**面向个人与团队的自托管 LLM API 网关**

自托管的 LLM API 网关，统一接入 OpenAI、Claude 等上游，提供多协议接口与跨协议请求/响应/流式转换。核心机制包括 provider/model 路由、模型映射与粘滞故障切换、凭据池多 Key 调度与 429 冷却、下游 API Key 与配额控制、用量统计观测、Hook 扩展与 Agent 配置集中管理。基于 Python 3.12+ 与 uv 运行，管理界面基于 Vue 3 且生产构建已内置；默认并发上限 128 个模型请求。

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

- 同时提供 OpenAI Chat Completions/Responses、Claude Messages 与图片接口，内置跨协议转换
- 凭据池多 Key 调度、并发配额与 429 冷却，Codex OAuth 账号切换
- 下游访问控制：API Key、模型权限、配额、IP 白名单与请求级脱敏
- 用量观测：Token、缓存命中、首字延迟、TPS 与费用，支持 Excel 导出

## 适用场景

- 为个人或团队把多个上游模型聚合到一个 API 入口
- 按模型权限和 Token 配额管理团队成员的调用
- 统计与观测各上游的用量、延迟与费用

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5:  面向个人与团队的自托管 LLM API 网关。
> L6:  统一接入 OpenAI、Claude 与兼容上游，在一个后台完成路由、认证、转换、观测与扩展。

## 星数曲线

```mermaid
xychart-beta
    title "VonSdite/LLM_Proxy 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-09", "2026-12-31"]
    y-axis "stars" 74 --> 78
    line [75, 76, 77, 77]
```

2026-12-02 75 → 2026-12-31 77（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `f1e990b5c44f` · [字段定义](../../DATASET.md)*
