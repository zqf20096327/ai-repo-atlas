# Vauth/duckapi

⭐ 3 · Go · MIT · 推送 2026-12-13 · [GitHub](https://github.com/Vauth/duckapi) · 个人维护

**把 Duck.ai 封装为 OpenAI 兼容 API 的本地网关**

单个 Go 静态二进制，将 Duck.ai 暴露为 OpenAI 兼容 API（/v1/chat/completions、/v1/models），使现有 OpenAI 客户端无需改动即可调用 Duck.ai 的模型。支持流式输出、图片/PDF 附件、工具调用（网关侧模拟）、JSON mode、reasoning_effort 两档映射，并内嵌终端仪表盘显示请求日志与延迟。上游不支持的参数只做校验不生效；匿名使用受每日预算限制，会话排队串行应答。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 兼容端点，流式输出与 usage chunk
- 网关侧模拟函数工具调用与 JSON mode 校验
- Duck.ai 内置 web search 与 image generation 工具
- 终端仪表盘（日志、计数器、平均延迟）

## 适用场景

- 让现有 OpenAI 代码直接调用 Duck.ai 的免费模型
- 在无 Node/Python 环境的设备（含 Termux）上运行本地 LLM 网关
- 通过仪表盘查看请求成功率与延迟

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3:  An OpenAI-compatible API for Duck.ai — one Go binary. No Node, no Python, no browser.
> L11: - **OpenAI-compatible API** — `POST /v1/chat/completions` and `GET /v1/models`, shaped after the OpenAI API referen

## 星数曲线

```mermaid
xychart-beta
    title "Vauth/duckapi 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2027-01-01 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `bad76a203c79` · [字段定义](../../DATASET.md)*
