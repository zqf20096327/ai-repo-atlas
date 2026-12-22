# snake-aabb-wtf/deepseek-web2api-free

⭐ 255 · Python · Unlicense · 推送 2026-12-20 · [GitHub](https://github.com/snake-aabb-wtf/deepseek-web2api-free) · 个人维护 · 中文 README

**将 DeepSeek 网页版转为 OpenAI/Anthropic 兼容 API 的代理**

基于 FastAPI 的反向代理服务：把 chat.deepseek.com 网页版私有 API 封装为 OpenAI 与 Anthropic 兼容端点，供已有 SDK 与客户端接入。提供流式/非流式对话、思维链（reasoning_content）、联网搜索、基于 DSML 提示词注入的工具调用、多轮会话、多账号池与滑动窗口限流，自动完成 WASM PoW 鉴权挑战。凭证需自行从浏览器提取 DeepSeek 的 Token 与 Cookies，账号存于 data/accounts.json。README 声明仅限学习研究使用，不保证稳定性。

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

- 提供 /v1/chat/completions 与 /v1/messages 双协议兼容端点
- 自动求解 WASM PoW（DeepSeekHashV1）鉴权挑战，无需官方 API Key
- 多账号池轮询、健康检查与 WebUI 管理面板
- DSML 提示词注入 + StreamSieve 流式筛分实现工具调用

## 适用场景

- 让只支持 OpenAI 格式的客户端接入 DeepSeek 网页账号
- 在脚本或 CI 中通过标准 SDK 调用 DeepSeek 对话
- 本地部署带账号池与统计面板的 DeepSeek 接入网关

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5: > 将 DeepSeek Chat (chat.deepseek.com) 的私有 API 转换为 OpenAI / Anthropic 兼容格式。
> L13: - **OpenAI 兼容** — `/v1/chat/completions` 与 `/v1/models` 接口，支持 `stream` 模式
> L22: - **Function Calling** — 基于 DSML（DeepSeek Markup Language）提示词注入实现工具调用

## 星数曲线

```mermaid
xychart-beta
    title "snake-aabb-wtf/deepseek-web2api-free 星数(近 20 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 222 --> 258
    line [225, 226, 228, 230, 231, 234, 241, 243, 242, 245, 244, 245, 246, 247, 248, 249, 251, 253, 254, 255]
```

2026-11-23 225 → 2026-12-22 255（+30）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `ffcbe51b1960` · [字段定义](../../DATASET.md)*
