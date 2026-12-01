# Q-shuang-dot/officeace2api

⭐ 44 · JavaScript · MIT · 推送 2026-11-04 · [GitHub](https://github.com/Q-shuang-dot/officeace2api) · 个人维护 · 中文 README

**把华为云 OfficeAce 模型网关反代成 OpenAI 兼容 API 的服务**

面向想用标准 OpenAI 兼容接口调用华为云 OfficeAce 模型网关的用户：项目提供 /v1/chat/completions（流式/非流式）、/v1/models、Function Calling 透传与 token 统计，并自带中文 Web 控制台管理多账号池、凭据续期、每日签到、用量统计与失败诊断。调度层含会话黏性、限流退避、熔断与模型兜底。零 npm 依赖，仅需 Node.js ≥20；账号可通过面板 PKCE 自助登录获取，不强制安装 OfficeAce 桌面端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供标准 OpenAI 兼容 API（/v1/chat/completions 流式 SSE + 非流式）
- 多账号号池：会话黏性、限流指数退避、连续失败熔断、积分熔断
- 自带中文 Web 控制台：账号池、用量统计、模型可用性矩阵、实时日志
- 零 npm 依赖，仅用 Node.js 内置模块运行

## 适用场景

- 让 Cherry Studio、LobeChat、Cline 等客户端接入 OfficeAce 网关的模型
- 管理多个华为云账号的凭据、积分与签到
- 在 429/5xx 时自动切换备用模型保证调用连续

## 场景标签

`模型网关` `聊天机器人` · 领域:Agent 开发

## 证据(README 行号)

> L10: 把一个模型网关反代成一整套标准 **OpenAI 兼容 API**，并自带一个中文控制台。
> L81: - **多账号号池**：首包延迟 + 在途数调度、会话黏性（长上下文尽量命中上游缓存）、满员短队列、限流指数退避、连续失败熔断、积分熔断（余额见底的号自动跳过）；冷却/熔断/黏性会落盘，重启不重置
> L93: - **Windows**（启动脚本是批处理；核心是纯 Node，非 Windows 可以 `node src/index.mjs` 直接起，但桌面端自动发现和 DPAPI 解密是 Windows 专属）

## 星数曲线

```mermaid
xychart-beta
    title "Q-shuang-dot/officeace2api 星数(近 11 点)"
    x-axis ["2026-10-29", "2026-10-31", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-14", "2026-11-19", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-01"]
    y-axis "stars" 27 --> 46
    line [33, 34, 28, 42, 43, 42, 43, 44, 45, 44, 44]
```

2026-10-29 33 → 2026-12-01 44（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 mid · 依据 README sha `b1d1551d8606` · [字段定义](../../DATASET.md)*
