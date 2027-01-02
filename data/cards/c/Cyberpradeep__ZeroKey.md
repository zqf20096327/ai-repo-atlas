# Cyberpradeep/ZeroKey

⭐ 20 · Python · 推送 2026-12-21 · [GitHub](https://github.com/Cyberpradeep/ZeroKey) · 个人维护

**把 ChatGPT 网页订阅转成本地 OpenAI 兼容 API 的桥接服务**

ZeroKey 在本机运行 Playwright Chromium 引擎，驱动用户的 ChatGPT 网页会话，将发往 http://127.0.0.1:8088/v1 的请求转为 OpenAI 格式响应。支持 system prompt 持久化、OpenAI tool_calls 结构化工具调用、合成 SSE 流式输出、Think 推理模式及 PDF/图片多模态附件。数据全程留在本机，零按 token 费用。声明仅限本地个人与教育用途，网页 UI 变更、Cloudflare 验证或平台服务条款可能影响可用性，Gemini 后端为实验性。安装需 Python 依赖与 Playwright Chromium。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 兼容 API，可直接配置 base_url 为本地端点
- 支持 OpenAI tool_calls 结构化工具调用与合成 SSE 流式输出
- 支持 ChatGPT 与实验性 Gemini 双后端（.env 切换）
- 会话一次性认证保存至 ./user_data/，后续免登录

## 适用场景

- 让 LangChain/CrewAI/AutoGen agent 零 token 成本跑多轮工具调用循环
- 把 Cursor、Continue.dev 等 IDE 助手指向本地端点写代码
- 批量跑文档摘要、数据抽取等流水线而不计 token 预算

## 场景标签

`浏览器自动化` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L10: > ZeroKey turns your personal ChatGPT web subscription into a **100% free, unlimited, local OpenAI-compatible API k
> L21: **ZeroKey bridges this gap.** It runs a persistent, automated Playwright Chromium engine on your machine. When your
> L54: |**Structured Tools**|Supported|Not supported|**Supported (OpenAI tool_calls)**|

## 星数曲线

```mermaid
xychart-beta
    title "Cyberpradeep/ZeroKey 星数(近 6 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-18", "2026-12-20", "2026-12-31", "2027-01-02"]
    y-axis "stars" 14 --> 21
    line [15, 16, 17, 18, 20, 20]
```

2026-12-03 15 → 2027-01-02 20（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `015188b7d9c9` · [字段定义](../../DATASET.md)*
