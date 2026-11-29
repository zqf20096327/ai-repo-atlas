# apimarthu2fpeug/ollama-alternatives

⭐ 81 · Python · NOASSERTION · 推送 2026-11-28 · [GitHub](https://github.com/apimarthu2fpeug/ollama-alternatives) · [官网](https://go.apimart.ai/k-b317c6) · 组织维护

**开发者通过一个 OpenAI 兼容密钥调用 APIMart 上的图像生成模型**

该仓库是 APIMart 平台上 `gemini-3-pro-image-preview`（Nano Banana Pro）模型的调用文档：提供 OpenAI 兼容端点 `https://api.apimart.ai/v1/images/generations`，提交任务后轮询获取结果；按张计费（起价 $0.03/张，4K $0.04），响应中返回实际扣费，失败任务退款；$1 起充、按量付费。README 含 curl 与 Python 示例、参数表和价格快照，声明该模型为第三方模型，本仓库不主张官方身份。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 兼容端点：一个 base URL 与 Authorization 头访问 300+ 图像/视频/语言模型
- 每张图计费并退款机制：completed 任务在 cost 字段报告实际扣费，failed 任务退款
- 异步任务队列：提交后轮询 GET /v1/tasks/{id}，支持批处理与重试
- 价格快照由 CI 刷新，data/model.json 与定价页同步

## 适用场景

- 通过 OpenAI 兼容接口调用 Gemini 3 Pro Image 生成 4K 图像
- 以图生图/图像编辑（image_urls 参考图输入）
- 按量付费接入，不绑定订阅或预付套餐

## 场景标签

`模型网关` `图像生成` · 领域:Agent 开发

## 证据(README 行号)

> L13: - **One key, entire catalog.** The same `https://api.apimart.ai/v1` base URL and `Authorization` header reach Nano 
> L26: Endpoint: `POST https://api.apimart.ai/v1/images/generations` (OpenAI-compatible), then poll `GET /v1/tasks/{task_i
> L97: Nano Banana Pro is a third-party model served through APIMart; this repository documents how to call it and publish

## 星数曲线

```mermaid
xychart-beta
    title "apimarthu2fpeug/ollama-alternatives 星数(近 5 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-11-06", "2026-11-08", "2026-11-29"]
    y-axis "stars" 50 --> 83
    line [52, 54, 52, 81, 81]
```

2026-10-27 52 → 2026-11-29 81（+29）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `484f52255455` · [字段定义](../../DATASET.md)*
