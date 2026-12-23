# snake-aabb-wtf/deepseek-web2api-free

⭐ 258 · Python · Unlicense · 推送 2026-12-20 · [GitHub](https://github.com/snake-aabb-wtf/deepseek-web2api-free) · 个人维护 · 中文 README

**为开发者把 DeepSeek 网页版转成 OpenAI 兼容 API 的代理**

基于 FastAPI 的反向代理，把 chat.deepseek.com 的私有 API 转换为 OpenAI 与 Anthropic 兼容格式，提供 /v1/chat/completions、/v1/messages、/v1/responses 等端点。支持流式与非流式、思维链 reasoning_content、联网搜索、基于 DSML 提示词注入的工具调用、图片输入；自动完成 WASM PoW 鉴权，使用浏览器提取的账号凭证而非官方 API Key。附带多账号池轮询、滑动窗口限流、Web 管理面板。需有效的 DeepSeek 账号且可访问其网页，仅声明用于学习研究，不保证稳定性。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Unlicense |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- OpenAI/Anthropic 双协议兼容端点与流式 SSE 输出
- 自动完成 WASM 工作量证明（DeepSeekHashV1）鉴权
- 多账号池轮询、健康检查与自动恢复
- 内置 Web 管理面板：请求统计、账号池与 API Key 管理

## 适用场景

- 给只支持 OpenAI 格式的客户端接入 DeepSeek 网页对话
- 在脚本/CI 中通过 OpenAI SDK 调用 DeepSeek 对话
- 为团队部署带限流和账号池的共享对话网关

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5: > 将 DeepSeek Chat (chat.deepseek.com) 的私有 API 转换为 OpenAI / Anthropic 兼容格式。
> L13: - **OpenAI 兼容** — `/v1/chat/completions` 与 `/v1/models` 接口，支持 `stream` 模式
> L22: - **Function Calling** — 基于 DSML（DeepSeek Markup Language）提示词注入实现工具调用

## 星数曲线

```mermaid
xychart-beta
    title "snake-aabb-wtf/deepseek-web2api-free 星数(近 21 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 222 --> 261
    line [225, 226, 228, 230, 231, 234, 241, 243, 242, 245, 244, 245, 246, 247, 248, 249, 251, 253, 254, 255, 258]
```

2026-11-24 225 → 2026-12-23 258（+33）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `b82f89bf4bb2` · [字段定义](../../DATASET.md)*
