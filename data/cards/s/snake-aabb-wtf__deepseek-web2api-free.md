# snake-aabb-wtf/deepseek-web2api-free

⭐ 249 · Python · Unlicense · 推送 2026-12-13 · [GitHub](https://github.com/snake-aabb-wtf/deepseek-web2api-free) · 个人维护 · 中文 README

**把 DeepSeek 网页版转成 OpenAI/Anthropic 兼容 API 的反向代理**

基于 FastAPI 的代理服务，读取用户从浏览器提取的 DeepSeek 网页凭证（Token/Cookies），自动完成 PoW（DeepSeekHashV1）鉴权挑战，将网页版私有 API 映射为 OpenAI /v1/chat/completions、Anthropic /v1/messages 与 /v1/responses 接口。支持流式/非流式、reasoning_content 思维链、联网搜索、基于 DSML 提示词注入的工具调用、多账号池轮询与滑动窗口限流。内置 Web 管理面板。README 声明仅供学习研究，需自备 DeepSeek 账号，不保证稳定性。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Unlicense |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 与 Anthropic 双协议兼容端点，支持流式 SSE
- 自动处理 WASM PoW 鉴权（DeepSeekHashV1），无需官方 API Key
- DSML 提示词注入 + StreamSieve 引擎实现 Function Calling
- 多账号池轮询、健康检查与 WebUI 管理面板

## 适用场景

- 让只支持 OpenAI 格式的客户端接入 DeepSeek 网页版模型
- 为脚本/CI/代理工具提供非交互式 API 入口
- 多账号轮询分摊网页版使用压力

## 场景标签

 · 领域:LLM 基础设施/API 接入

## 证据(README 行号)

> L5: > 将 DeepSeek Chat (chat.deepseek.com) 的私有 API 转换为 OpenAI / Anthropic 兼容格式。
> L13: - **OpenAI 兼容** — `/v1/chat/completions` 与 `/v1/models` 接口，支持 `stream` 模式
> L24: - **PoW 鉴权** — 自动完成 WASM 工作量证明（DeepSeekHashV1）挑战

## 星数曲线

```mermaid
xychart-beta
    title "snake-aabb-wtf/deepseek-web2api-free 星数(近 19 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-17"]
    y-axis "stars" 221 --> 251
    line [225, 223, 224, 225, 226, 228, 230, 231, 234, 241, 243, 242, 245, 244, 245, 246, 247, 248, 249]
```

2026-11-18 225 → 2026-12-17 249（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 mid · 依据 README sha `10db5789dc0c` · [字段定义](../../DATASET.md)*
