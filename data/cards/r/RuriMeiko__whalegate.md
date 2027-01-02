# RuriMeiko/whalegate

⭐ 34 · Rust · MIT · 推送 2026-11-04 · [GitHub](https://github.com/RuriMeiko/whalegate) · 个人维护 · 中文 README

**把 DeepSeek 网页会话转为 OpenAI 兼容 API 的自托管网关**

以 Rust 编写的网关，将用户自己的 chat.deepseek.com 网页会话封装为标准 OpenAI 风格 /v1/chat/completions 端点：支持流式与非流式、/v1/models、tools 与 tool_choice 及 JSON Schema 校验、image_url 视觉输入、reasoning_effort 映射 DeepThink。提供多账号池调度（最少占用+并发上限+冷却）、失败转移（最多 3 次）、PoW 求解器、会话状态延续、仪表盘与自更新。README 明确建议正式工作使用官方付费 API，自动化网页端可能导致账号被锁。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 兼容端点：/v1/chat/completions（流式/非流式）与 /v1/models
- 工具调用：tool_choice、JSON Schema 校验、损坏调用前定向纠错重试
- 账号池：最少占用调度、每账号并发上限、升级式冷却与失败转移（至多 3 次）
- 内置 DeepSeekHashV1 PoW 求解器与一键书签/扩展会话采集

## 适用场景

- 让 Cline、Continue、LiteLLM 等走 OpenAI 协议的客户端使用自己的 DeepSeek 网页账号
- 个人自动化与 DeepSeek 协议研究实验
- 多账号池化并查看延迟、用量与等效 API 成本

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L11: **whalegate** turns your own `chat.deepseek.com` web sessions into a standard OpenAI-style `/v1/chat/completions` e
> L22: |🔌 **OpenAI-compatible**|`POST /v1/chat/completions` (stream and non-stream) and `GET /v1/models`. Responses use th

## 星数曲线

```mermaid
xychart-beta
    title "RuriMeiko/whalegate 星数(近 5 点)"
    x-axis ["2026-12-04", "2026-12-18", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 30 --> 35
    line [31, 32, 33, 34, 34]
```

2026-12-04 31 → 2027-01-02 34（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `ff49a3799fce` · [字段定义](../../DATASET.md)*
